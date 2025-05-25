Spring Boot 애플리케이션에 Spring Batch CronJob을 적용한 뒤, Locust를 활용해 **대량 동시 요청 부하 테스트**를 진행한 결과를 정리했습니다.

## 테스트 목적
* 배치 작업을 애플리케이션 **외부 모듈로 분리**하고 **Kubernetes CronJob으로 실행**하여 시스템 성능 개선 여부를 검증
* 배치 분리를 통해 **API 응답 속도 향상** 및 **서버 부하 분산** 효과 확인

***
## 테스트 환경

| 구성 요소 | 기술 스택 |
|------------|------|
| Application | `Spring Boot 3.4.4` |
| DB | `MariaDB` |
| 배치 모듈 | `Spring Batch` |
| 컨테이너 빌드 | `docker` |
| 스케줄러 | `Kubernetes CronJob` |
| 모니터링 | `grafana` |

***
## yaml 파일 설정
```
apiVersion: batch/v1
kind: CronJob
spec:
  schedule: "0 3 1-7 * 1"
  startingDeadlineSeconds: 40 
  concurrencyPolicy: Forbid   
  successfulJobsHistoryLimit: 0 
  failedJobsHistoryLimit: 0    

```

***
## 부하 테스트 시나리오
**batch 실행 시간:** 매 5분 마다
**테스트 시간:** 약 30분
**grafana 구성:** JVM CPU사용량, JVM 메모리 사용량, 디스크 사용량

***
## 테스트 결과

### 처리량(Requests per Second)

* Spring Batch 스케쥴

![배치 개선 전](https://github.com/user-attachments/assets/5a213eee-c62f-4e65-b41f-8304baeaa7e0)

* Module 분리 후 CronJob 설정

![한화시스템_Beyond_SW_캠프_12기_최종_프로젝트_발표_3팀 pptx](https://github.com/user-attachments/assets/a156f330-056d-48e5-9467-095f72518940)

* JVM CPU 사용량
     * 배치 작업으로 인한 CPU 부하가 현저히 줄어듦
     * 특정 인스턴스에 편중되었던 작업이 분산되거나 최적화 됨

* JVM 메모리 사용량
     * 일정 수준의 메모리 최적화가 이루어짐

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