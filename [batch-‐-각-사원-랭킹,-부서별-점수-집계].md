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

* Spring Batch 스케쥴

![배치 개선 전](https://github.com/user-attachments/assets/5a213eee-c62f-4e65-b41f-8304baeaa7e0)

* Module 분리 후 CronJob 설정

![한화시스템_Beyond_SW_캠프_12기_최종_프로젝트_발표_3팀 pptx](https://github.com/user-attachments/assets/a156f330-056d-48e5-9467-095f72518940)

***
### 분석
* JVM CPU 사용량
     * 배치 작업으로 인한 CPU 부하가 현저히 줄어듦
     * 특정 인스턴스에 편중되었던 작업이 분산되거나 최적화 됨

* JVM 메모리 사용량
     * 일정 수준의 메모리 최적화가 이루어짐

***
## 인사이트
* 배치 시스템이 모듈화되거나 분산 배포되면서 **리소스 병목 현상이 크게 줄어듦**
* **CPU, 메모리, 디스크 측면 모두에서 서버 부담이 완화**되었으며, **운영 안정성**과 **확장성 확보** 측면에서 **긍정적**으로 개선 됨.

***
## 최종 결론
CronJob 기반 Batch처리는 **JVM CPU 사용량 전반에서 안정성과 성능이 향상** 측면에서 매우 효과적인 전략임을 검증했습니다.