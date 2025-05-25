Spring Boot 애플리케이션에 MongoDB를 연결한 뒤, Locust를 활용해 **대량 동시 요청 부하 테스트**를 진행한 결과를 정리했습니다.

## 테스트 목적
* 회사 직원들의 **비정형 데이터**인 ESG 활동 정보를 MongoDB에 저장하고, 대량 조회 시에도 **안정적인 성능을 유지**하는지 확인
* 활동 조회 요청(POST) 시 기존 MariaDB와 비교하여 MongoDB의 **성능 개선 효과**를 검증

***
## 테스트 환경

| 구성 요소 | 기술 스택 |
|------------|------|
| Application | `Spring Boot 3.4.4` |
| DB | `MongoDB, MariaDB` |
| 부하 테스트 도구 | `Locust 2.37.1` |

***
## Repository 설정
```
public interface EsgActivityRepository extends MongoRepository<EsgActivity, Long> {...}
```

***
## 부하 테스트 시나리오
**가상 사용자 수:** 100명 동시 접속
**Ramp-up 속도:** 초당 10명씩 진입
**테스트 시간:** 약 2
**Locust 구성:** 사용자 시나리오 기반 task weight 조정

***
## 테스트 결과

### 처리량(Requests per Second)

* MariaDB

![개선 전](https://github.com/user-attachments/assets/82e3ef96-41b7-4779-94f7-d626622494ef)

* MongoDB

![db 개선 후](https://github.com/user-attachments/assets/ddf7f4d8-1246-4779-b98f-847d77b37c0e)

MongoDB 도입 전, 부하 증가에 따라 **RPS 급감 및 지연 시간 급증 현상이 발생**해, 확실한 **성능 병목 발생**.
MongoDB 도입 후, 동시 요청 **40 RPS 수준에서도 지속적인 처리 성능** 유지 달성.

***
## 응답 시간(Response Time)

개선 전
* 50th (중간값), 95th Percentile 모두 **급격히 상승**
* 최고 **70,000ms **(70초)에 달하는 응답 시간 발생
* 시스템이 부하를 감당하지 못하고, **지연이 크게 증가**

개선 후
* 50th: 평균 **300ms 이하**
* 95th: 평균 **600~700ms 사이**
* 응답 시간 분산이 적고, 고르게 유지됨

***
### 상세 통계 테이블

* 개선 전

![개선 전1](https://github.com/user-attachments/assets/b14b2b0f-8f66-4b7b-81b8-add50d9c11bc)

* 개선 후

![db 개선후1](https://github.com/user-attachments/assets/fd7ee522-5a6b-4e7a-a183-ecb8a940646a)

***
## 분석
* **고속 읽기 성능:** 비정형 데이터 구조에서도 빠른 조회 응답 가능
* **확장성:** 수평 확장(Sharding 등)으로 대량 트래픽 처리에 유리
* **데이터 모델 유연성:** ESG 활동과 같은 비정형/다양한 구조 데이터에 적합
* **성능 안정성:** 부하 환경에서도 처리량 유지 및 실패 없음
* **응답 사이즈 최적화:** 필요한 필드만 조회 가능해 네트워크 사용량 절감

***
## 응답 및 인사이트
* MongoDB 도입을 통해 시스템은 **10배 이상의 처리량**, **60배 이상의 응답 속도** 향상, **0% 실패율**이라는 성능적 비약을 달성하였으며, 이는** 비정형 데이터 처리에 MongoDB가 매우 적합**함을 실증적으로 보여준다.
* 운영 고려사항
    *  연관된 여러 컬렉션에 걸친 데이터 업데이트 시 **2단계 작업이나 트랜잭션 고려**
    *  MongoDB는 인증이 기본 비활성화 상태이기 때문에 운영 환경에서는 반드시 **Role-Based Access Control(RBAC) 적용** 및 **IP 화이트리스트, TLS/SSL, 암호화** 설정

***
## 최종 결론

MongoDB는 비정형 데이터 기반 시스템에서 **성능, 확장성, 운영 유연성**을 동시에 확보할 수 있는 최적의 선택이며, **기존 관계형 데이터베이스의 한계를 효과적으로 극복**할 수 있다.