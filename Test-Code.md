> [!WARNING]  
> 현재 `@Transactional` 로 의한 **트랜잭션 경계 관련 이슈**가 존재함!
> 
> 관련 pr : https://github.com/dnd-side-project/dnd-11th-5-backend/pull/155



# 참고 자료

[[IntelliJ] Live Template 생성](https://www.notion.so/IntelliJ-Live-Template-72d1ea8f51c54e198874bd64bd4ea35a?pvs=21)

- **테스트 객체 생성 라이브러리**
    - https://github.com/naver/fixture-monkey
    - https://d2.naver.com/news/2459981
- **테스트 전략 관련**
    - https://hyunminh.github.io/test-coverage/  (아주 이해가 잘 되는 글입니다...)
    - https://github.com/cheese10yun/spring-guide/blob/master/docs/test-guide.md#integrationtest
        - `xxxTestSupports` 구현할 때, 많은 부분을 참고하였습니다.
- **그 외**
    - https://www.youtube.com/watch?v=n01foM9tsRo&ab_channel=우아한테크

# Guide
> **참고 자료**의 많은 부분을 참고하였으므로, 해당 자료를 먼저 읽는 것을 추천

## 기본 테스트 전략

## given / when / then

- [[IntelliJ] Live Template 생성](https://www.notion.so/IntelliJ-Live-Template-72d1ea8f51c54e198874bd64bd4ea35a?pvs=21) 을 통해 자동으로 코드를 생성할 수 있습니다.

- `given` : 테스트를 위한 모든 준비 단계
- `when` : 어떤 행위를 했을 때
- `then` : 어떠한 결과가 나와야 한다.

### 예시

```java
@DisplayName("주문 생성 시 주문 등록 시간을 기록한다.")
@Test
public void registeredDateTime() {
    // given
    LocalDateTime registeredDateTime = LocalDateTime.now();
    List<Product> products = List.of(
       createProduct("001", 1000),
       createProduct("002", 2000)
    );

    // when
    Order order = Order.create(products, registeredDateTime);

    // then
    assertThat(order.getRegisteredDateTime()).isEqualTo(registeredDateTime);
}

```

## Unit 테스트

- 주로 도메인 테스트 진행시 사용
- **해피 케이스**와 **예외 케이스** 두 가지 경우에 대해 모두 테스트를 작성한다.
    - **경계값 테스트**를 진행한다.

### 예시

```java
@DisplayName("재고를 주어진 개수만큼 차감할 수 있다.")
@Test
public void deductQuantity() {
    // given
    Stock stock = Stock.create("001", 1);
    int quantity = 1;

    // when
    stock.deductQuantity(quantity);

    // then
    assertThat(stock.getQuantity()).isZero();
}

@DisplayName("재고보다 많은 수의 수량으로 차감 시도하는 경우 예외가 발생한다.")
@Test
public void deductQuantity2() {
    // given
    Stock stock = Stock.create("001", 1);
    int quantity = 2;

    // when
    // then    assertThatThrownBy(() -> stock.deductQuantity(quantity))
       .isInstanceOf(IllegalArgumentException.class)
       .hasMessage("차감할 재고 수량이 없습니다.");
}

```

## 통합 테스트

- `IntergrationTestSupport` 를 extends 하여 사용하나, mocking 등으로 서비스 환경이 달라진다면 따로 작성한다.
- [참고자료 : 더즈, 티키의 Classic TDD VS Mockist TDD](https://www.youtube.com/watch?v=n01foM9tsRo&ab_channel=%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC)
    - classic 으로 주로 진행하되, 서비스 테스트에서 다른 서비스나 혹은 너무 복잡한 데이터셋팅이 있다면 mokup 한다.
        - `MockupTestSupport` 를 extends 한다.

## 레이어 별 테스트 전략

## 컨트롤러 테스트

- 검증해야 하는 것 : client 에서 넘어온 값에 대한 validation
    - **하위 레이어를 mocking 하여 처리한다.**
- `ControllerTestSupport` 를 extends 하여 사용한다.

```java
@ActiveProfiles("test")
@WebMvcTest(controllers = {
    HelloController.class, // 사용하는 컨트롤러 여기에 추가
})
public abstract class ControllerTestSupport {
    @Autowired
    protected MockMvc mockMvc;

    @Autowired
    protected ObjectMapper objectMapper;

    // 모킹할 빈 추가
    // @MockBean
    // protected ProductService productService;
}

```

### 예시 코드

```java
class ProductControllerTest extends ControllerTestSupport {

    @DisplayName("신규 상품을 등록한다.")
    @Test
    public void createProduct() throws Exception {
       // given
       ProductCreateRequest request = ProductCreateRequest.builder()
          .type(ProductType.HANDMADE)
          .sellingStatus(ProductSellingStatus.SELLING)
          .name("레몬에이드")
          .price(4000)
          .build();

       // when // then
       mockMvc.perform(
             post("/api/v1/products/new")
                .content(objectMapper.writeValueAsString(request))
                .contentType(MediaType.APPLICATION_JSON)
          )
          .andDo(print()) // 자세한 로그 보기
          .andExpect(status().isOk());
    }

    @DisplayName("신규 상품을 등록할 때 상품 타입은 필수값이다.")
    @Test
    public void createProductWithoutType() throws Exception {
       // given
       ProductCreateRequest request = ProductCreateRequest.builder()
          .sellingStatus(ProductSellingStatus.SELLING)
          .name("레몬에이드")
          .price(4000)
          .build();

       // when // then
       mockMvc.perform(
             post("/api/v1/products/new")
                .content(objectMapper.writeValueAsString(request))
                .contentType(MediaType.APPLICATION_JSON)
          )
          .andDo(print()) // 자세한 로그 보기
          .andExpect(status().isBadRequest())
          // 응답으로 내려온 json 객체 검증하기
          .andExpect(jsonPath("$.code").value("400"))
          .andExpect(jsonPath("$.status").value("BAD_REQUEST"))
          .andExpect(jsonPath("$.message").value("상품 타입은 필수입니다."))
          .andExpect(jsonPath("$.data").isEmpty())
       ;
    }

    @DisplayName("신규 상품을 등록할 때 상품 이름은 필수값이다.")
    @Test
    void createProductWithoutName() throws Exception {
       // given
       ProductCreateRequest request = ProductCreateRequest.builder()
          .type(ProductType.HANDMADE)
          .sellingStatus(ProductSellingStatus.SELLING)
          .price(4000)
          .build();

       // when // then
       mockMvc.perform(
             post("/api/v1/products/new")
                .content(objectMapper.writeValueAsString(request))
                .contentType(MediaType.APPLICATION_JSON)
          )
          .andDo(print())
          .andExpect(status().isBadRequest())
          .andExpect(jsonPath("$.code").value("400"))
          .andExpect(jsonPath("$.status").value("BAD_REQUEST"))
          .andExpect(jsonPath("$.message").value("상품 이름은 필수입니다."))
          .andExpect(jsonPath("$.data").isEmpty())
       ;
    }

    @DisplayName("신규 상품을 등록할 때 상품 가격은 양수이다.")
    @Test
    public void createProductWithZeroPrice() throws Exception {
       // given
       ProductCreateRequest request = ProductCreateRequest.builder()
          .type(ProductType.HANDMADE)
          .sellingStatus(ProductSellingStatus.SELLING)
          .name("레몬에이드")
          .price(0)
          .build();

       // when // then
       mockMvc.perform(
             post("/api/v1/products/new")
                .content(objectMapper.writeValueAsString(request))
                .contentType(MediaType.APPLICATION_JSON)
          )
          .andDo(print()) // 자세한 로그 보기
          .andExpect(status().isBadRequest())
          // 응답으로 내려온 json 객체 검증하기
          .andExpect(jsonPath("$.code").value("400"))
          .andExpect(jsonPath("$.status").value("BAD_REQUEST"))
          .andExpect(jsonPath("$.message").value("상품 가격은 양수여야 합니다."))
          .andExpect(jsonPath("$.data").isEmpty())
       ;
    }

    @DisplayName("판매 상품을 조회한다.")
    @Test
    public void getSellingProducts() throws Exception {
       // given
       List<ProductResponse> result = List.of();
       when(productService.getSellingProducts()).thenReturn(result);

       // when // then
       mockMvc.perform(
             get("/api/v1/products/selling")
          )
          .andDo(print())
          .andExpect(status().isOk())
          .andExpect(jsonPath("$.code").value("200"))
          .andExpect(jsonPath("$.status").value("OK"))
          .andExpect(jsonPath("$.message").value("OK"))
          // 다른 부분은 service와 repository 에서 검증이 되었으므로
          // controller 에서는 원하는 형태, (여기선) Array 형태인지 정도로 검증한다.
          .andExpect(jsonPath("$.data").isArray());
    }
}

```

## 서비스 테스트

- 가능하다면 mockup 없이 진행한다.
    - 그러나 다른 서비스 혹은 너무 복잡한 데이터 셋팅이라면 mockup 한다.
- mocking 없이 진행한다면 `IntergrationTestSupport` 를 extends 하여 사용하고, mocking 하여 사용한다면 해당 클래스에 대해서는 따로 환경을 설정한다.


> 🔥 **주의사항**
> 
> 각 테스트에 대한 rollback 편의를 위해, `IntergrationTestSupport` 에 `@Transactional` 애노테이션을 추가하였으나 이 경우 **service layer에서 트랜잭션을 빼먹었을 경우** 에 주의하어야 합니다.

## 리포지토리 테스트

- 직접 짠 query, queryDSL 에 대한 테스트를 우선으로 한다.
- 결과보다는 쿼리가 어떻게 나가는지 확인하는 걸 우선으로 한다.