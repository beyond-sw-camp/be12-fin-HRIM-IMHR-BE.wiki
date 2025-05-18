## 2.1 클러스터 구성 및 배포 구조

IMHR 프로젝트는 **서비스의 안정적 배포와 유연한 확장성 확보**를 위해 Kubernetes 기반의 클러스터 환경을 도입하였습니다.  
Kubernetes는 컨테이너화된 애플리케이션을 자동으로 배포, 스케일링, 복구할 수 있는 현대적인 인프라 플랫폼으로, CI/CD 시스템과도 높은 연동성을 가집니다.


#### ✅ Kubernetes를 도입한 이유

| 목적 | 설명 |
|------|------|
| **무중단 배포 실현** | Pod 단위로 롤링 배포 또는 Blue/Green 전략 적용 가능 |
| **서비스 복원력 확보** | 장애 발생 시 자동 재시작, 헬스 체크 기반 복구 |
| **컨테이너 기반 일관성 유지** | 로컬/운영 환경 간 환경 차이 최소화 |
| **CI/CD 시스템과의 높은 연계성** | Jenkins 및 ArgoCD와 자연스럽게 통합 가능 |
| **마이크로서비스 확장성 대응** | 향후 서비스 확장 및 도메인 분리에 유리한 구조 제공 |


#### ✅ 클러스터 구성

- **노드 구성**
  - Master 1대 / Worker 4대의 클러스터 구성
  - 테스트(batch-test 등)/운영 환경 분리는 네임스페이스 기반으로 처리

- **네임스페이스 전략**
  - `imhr`: 메인 서비스 네임스페이스
  - `kube-system`, `argocd` 등은 시스템 컴포넌트용으로 분리

- **배포 구조**
  - 주요 컴포넌트는 각각의 `Rollout` 또는 `Deployment`로 배포
  - Backend, Frontend, MariaDB, Grafana 등을 개별 Pod로 분리 운영

- **배포 방식**
  - `kubectl` 및 `ArgoCD`를 통해 YAML 파일 기반 배포 수행
  - Jenkins가 GitOps 배포 브랜치에 수정 커밋을 올리면 ArgoCD가 Sync 수행


#### ✅ 도구 사용 여부

| 항목 | 사용 여부 | 설명 |
|------|-----------|------|
| **kubectl** | ✅ | 초기 수동 배포, 기타 configmap, 서비스 설정 및 디버깅용으로 사용 |
| **Helm** | ❌ | 현재는 단일 서비스 중심의 배포이므로 사용하지 않음 |
| **ArgoCD** | ✅ | GitOps 기반의 배포 자동화 도구로 사용 중 |


IMHR 프로젝트는 Kubernetes를 통해 **일관된 배포, 빠른 롤백, 유연한 확장성**을 확보하고 있으며, 클러스터 환경이 DevOps 파이프라인과 유기적으로 연계되도록 설계되어 있습니다.

<hr/>

## 2.2 핵심 리소스 설계

IMHR 프로젝트에서는 Kubernetes의 다양한 리소스를 활용하여 애플리케이션 구성 요소를 세분화하고, 유연한 배포 및 설정 관리를 실현하였습니다.  
특히 Argo Rollouts, ConfigMap, Secret, PVC 등은 배포 전략, 환경 분리, 데이터 지속성 확보에 핵심적으로 기여하고 있습니다.

#### ✅ Rollout vs Deployment

| 항목 | 비교 | IMHR 선택 |
|------|------|-----------|
| **Deployment** | 기본적인 배포 리소스, Rolling Update 지원 | ✅ |
| **Rollout** | Argo Rollouts 확장 리소스, Blue/Green 및 Canary 전략 지원 | ✅ |

IMHR는 **Blue/Green 배포 전략을 적용하기 위해 Rollout 리소스를 선택**하였습니다.
이를 통해 운영 중인 서비스와 새 버전을 병렬로 띄운 뒤, 문제가 없을 때 트래픽을 전환하는 구조를 구현하였습니다.
다만, Grafana와 같이 계속해서 새 버전을 업데이트 할 상황이 없는 경우 Deployment를 사용하였습니다.


#### ✅ 설정 관리: ConfigMap & Secret

- **ConfigMap**
  - 환경 변수 설정 값을 관리
  - 예: API URL, 파일 경로, 환경 구분 변수 등

- **Secret**
  - 민감한 정보(데이터베이스 비밀번호 등)를 안전하게 저장
  - base64 인코딩되어 Kubernetes 내부에서만 접근 가능
  - 현재는 ArgoCD나 Jenkins에 직접 삽입하지 않고, Kubernetes Secret 리소스로만 관리

> 설정 값은 `envFrom.configMapRef` 및 `envFrom.secretRef`를 통해 컨테이너에 주입됩니다.

#### ✅ 데이터 관리: PVC & Volume

- **PersistentVolumeClaim (PVC)**
  - 파일 업로드/다운로드 데이터를 저장하는 용도로 사용

- **Volume Mount 방식**
  - 모든 Pod에 `/mnt` 경로로 볼륨 마운트
  - 공유 스토리지가 필요한 서비스 간 데이터 접근을 가능하게 함

> 예: backend-rollout.yml 내부에서 pvc를 마운트하여 `/mnt`에 연결


#### 🗂 기타 리소스 활용

| 리소스 | 역할 |
|--------|------|
| **Service** | `ClusterIP` 또는 `Headless`로 서비스 접근 제어 |
| **Namespace** | 시스템 구성 간 논리적 분리 |
| **Labels/Selectors** | Rollout, Service, PVC 등을 연결하는 기준으로 사용 (`app: back-bluegreen` 등)

이러한 핵심 리소스들의 설계를 통해, IMHR 프로젝트는 **지속 가능하고 유연한 인프라 구성을 실현**하고 있으며, 서비스 변경에도 일관성과 안정성을 유지할 수 있도록 설계되어 있습니다.

<hr/>

## 2.3 서비스 디스커버리 및 네트워크 구성

IMHR 프로젝트에서는 Kubernetes 기본 네트워킹 기능을 활용하여 **서비스 간 통신, 외부 접근, 클러스터 내 DNS 기반 연결**을 구성하였습니다.  
이를 통해 각 컴포넌트는 유연하게 상호 연결되며, 네임스페이스와 결합된 구조로 네트워크 충돌을 방지하고 명확한 서비스 구조를 유지합니다.


#### ✅ 서비스 디스커버리 방식

- **ClusterIP (기본)**  
  Kubernetes 내부에서만 접근 가능한 가상 IP 제공  
  예: `backend-svc.imhr.svc.cluster.local` 형태로 내부 서비스 탐색

- **Headless Service**  
  DNS를 통해 StatefulSet 또는 Pod를 직접 찾을 수 있도록 구성  
  예: `mariadb-0.mariadb-svc.imhr.svc.cluster.local` 형태로 Pod에 직접 연결


#### ✅ 서비스 이름 및 FQDN 구성

- **기본 DNS 패턴**  
  `<서비스명>.<네임스페이스>.svc.cluster.local`

- **예시**

| 목적                  | 주소                                             |
|-----------------------|--------------------------------------------------|
| Backend 서비스        | `backend-svc.imhr.svc.cluster.local`             |
| MariaDB Pod 직접 접근 | `mariadb-0.mariadb-svc.imhr.svc.cluster.local`   |

> IMHR 프로젝트에서는 **StatefulSet 접근 시 FQDN을 전체로 작성**해야 함을 강조하였습니다.


#### ✅ 외부 접근 방식

- 현재는 프론트엔드를 제외하고서는 **Ingress 또는 LoadBalancer를 통한 외부 노출을 최소화**하고, 내부 테스트 및 운영은 클러스터 내부에서 처리  
- ArgoCD, Kubernetes-dashboard 등의 내부 도구 접근은 `kubectl port-forward` 또는 NodePort 방식 사용


#### 📌 네트워크 설계의 장점

- **DNS 기반 통신**으로 IP 변경에도 안정적  
- **FQDN 체계 확립**으로 명확한 연결 경로 유지  
- **내부 통신 중심 구성**으로 보안성 확보  
- **서비스 타입별 역할 구분** (ClusterIP vs Headless)


IMHR 프로젝트는 Kubernetes의 서비스 디스커버리와 DNS 네이밍 규칙을 적극 활용하여 **신뢰성 높은 네트워크 구조**를 구현하였습니다.

<hr/>

## 2.4 운영 및 모니터링 고려 사항

IMHR 프로젝트는 현재 **Istio Telemetry**, **Kiali**, **ArgoCD Dashboard**를 중심으로 운영 상태를 모니터링하고 있으며, 향후 확장성을 위해 추가 도구 도입을 검토하고 있습니다.


#### ✅ 현재 사용 중인 모니터링 도구

- **Istio Telemetry**  
  Envoy Proxy 메트릭(요청 수, 지연 시간, 에러율 등)을 수집

- **Kiali**  
  Istio 서비스 메시 시각화 대시보드 제공

- **ArgoCD Dashboard**  
  애플리케이션 상태(Health, Sync Status)를 실시간 시각화


#### ✅ 향후 도입 검토 항목

| 도구                      | 용도                                | 기대 효과                            |
|---------------------------|-------------------------------------|--------------------------------------|
| **Metrics Server**        | Pod 자원 사용량(CPU/메모리) 수집    | HPA 도입을 위한 리소스 지표 확보     |
| **Prometheus + Grafana**  | 시계열 메트릭 수집 및 대시보드 구성 | 심층 모니터링, 알람 설정, 트렌드 분석 |
| **ELK Stack**             | 로그 집약 및 분석                   | 중앙집중식 로그 관리, 검색/알람 기능  |


#### 📌 향후 모니터링 전략

1. **메트릭 기반 알림**  
   주요 지표(CPU, 메모리, 에러율 등) 임계치 초과 시 Slack/Email 알림 연동  

2. **로그 집약 및 추적**  
   애플리케이션 로그는 stdout/stderr → Fluentd/Fluent Bit → 중앙 로그 스토리지(ELK, Loki 등)  

3. **대시보드 통합**  
   Istio, Kiali, ArgoCD 데이터를 하나의 통합 대시보드에 구성하여 운영 편의성 극대화  

4. **정기 검토 및 개선**  
   분기별 모니터링 구성 리뷰 및 지표·알람 튜닝으로 안정성 지속 강화  


IMHR 프로젝트는 이와 같은 모니터링 고려 사항을 토대로 **운영 안정성과 장애 대응 역량을 지속적으로 향상**시켜 나갈 계획입니다.  
