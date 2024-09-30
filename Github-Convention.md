## Branch Strategy
### 트렁크 기반 개발 (Trunk-Based Development, TBD) + gitflow 혼종 방식
- 모든 개발자가 단일 코드 베이스의 '트렁크' 라는 주 브랜치에서 작업을 수행하는 방식
→ `main` 이라는 주 브랜치 하나를 운용하고, 새로운 기능을 만들기 위해서는 `main`에서 피쳐 브랜치를 만들어서 작업을 하고, PR(Pull Request)을 올린다.
- [실제 적용 사례](https://tech.mfort.co.kr/blog/2022-08-05-trunk-based-development/)
- **관련 자료**
    - https://www.atlassian.com/ko/continuous-delivery/continuous-integration/trunk-based-development
    - https://f-lab.kr/insight/trunk-based-development
    - https://www.jetbrains.com/ko-kr/teamcity/ci-cd-guide/concepts/trunk-based-development/
    - [[CI/CD 를 위한 브랜치 전략](https://www.jetbrains.com/ko-kr/teamcity/ci-cd-guide/concepts/branching-strategy/)](https://www.jetbrains.com/ko-kr/teamcity/ci-cd-guide/concepts/branching-strategy/)
    - [[LG유플러스의 소스 브랜치 전략과 CI/CD 환경 (1부)](https://techblog.uplus.co.kr/lg%EC%9C%A0%ED%94%8C%EB%9F%AC%EC%8A%A4%EC%9D%98-%EC%86%8C%EC%8A%A4-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5%EA%B3%BC-ci-cd-%ED%99%98%EA%B2%BD-1%EB%B6%80-94c3d767b2be)](https://techblog.uplus.co.kr/lg%EC%9C%A0%ED%94%8C%EB%9F%AC%EC%8A%A4%EC%9D%98-%EC%86%8C%EC%8A%A4-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5%EA%B3%BC-ci-cd-%ED%99%98%EA%B2%BD-1%EB%B6%80-94c3d767b2be)
- **정리**
    - `main` 브랜치 : 항상 배포 가능한 상태 유지하는 브랜치
    - `feature` 브랜치 (네이밍의 경우, 브랜치 성격에 맞게 짓는다)
        - 새로운 기능 개발 시 `main` 에서 생성
        - 개발이 완료되면 pr을 통해 main 에 merge
            - 이 과정에서 CI 가 적용되어 코드 리뷰 + 테스트 수행
        - main 과 merge 되면 바로 배포로 이어진다.