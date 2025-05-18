## 1.1 CI/CD 구성 개요

**CI/CD**(Continuous Integration & Continuous Delivery/Deployment)는 개발부터 배포까지의 과정을 자동화하여, 소프트웨어를 빠르고 안정적으로 릴리스할 수 있도록 도와주는 개발 문화이자 기술 프로세스입니다.  
IMHR 프로젝트에서는 CI/CD를 통해 **코드 품질을 유지하면서 효율적인 운영 환경을 구축**하는 것을 목표로 하였습니다.


#### ✅ 목적

- **신속하고 안정적인 서비스 배포 자동화**
- **사람에 의한 수동 배포 실수 방지** 
- **일관된 운영 환경 유지**


#### ✅ IMHR 프로젝트 내 CI/CD 역할

IMHR 시스템의 CI/CD 체계 요소는 각각 다음과 같은 역할을 수행합니다 :

- **Jenkins**  
  - Git 저장소와 연동된 CI 서버로, 프론트엔드 및 백엔드 변경사항에 대해 자동 빌드, Docker 이미지 생성, yaml파일 수정 및 Github 푸시를 처리합니다.

- **ArgoCD**  
  - GitOps 기반의 CD 도구로, Git에 정의된 Kubernetes 리소스를 기준으로 자동 배포, 상태 동기화, 롤백/이력 관리 기능을 제공합니다.

- **GitHub Webhook**  
  - 코드 커밋 후 PR 병합 시 Jenkins가 자동으로 트리거되도록 구성되어 있습니다.


이러한 구조를 통해 **개발자의 커밋이 자동으로 운영 환경까지 연결되는 신뢰 가능한 자동화 배포 라인**을 형성하였으며, 신규 기능의 무중단 배포와 빠른 피드백 사이클을 가능하게 합니다.

<hr/>

## 1.2 사용 기술 및 선택 이유

IMHR 프로젝트에서는 **CI 도구로 Jenkins**, **CD 도구로 ArgoCD**를 채택하였으며, 이 조합은 다양한 대안들과 비교했을 때 **유연성과 제어력**, 그리고 **GitOps 기반 배포 전략**을 만족시키는 최적의 구조였습니다.  
아래는 선택된 기술과 그 이유를 대안들과의 비교를 통해 설명합니다.


#### ✅ 최종 선택: **Jenkins + ArgoCD**

- **Jenkins**: CI 단계에서 코드 빌드, 테스트, Docker 이미지 생성 및 푸시
- **ArgoCD**: Git 저장소의 배포 리소스를 감지하고 Kubernetes에 자동 배포 (GitOps 방식)


### 🔍 대안 비교

| 조합 | 장점 | 단점 |
|------|------|------|
| **① Jenkins 단독 사용** | - 매우 유연한 커스텀 스크립트 작성 가능<br>- 기업에서 널리 검증된 툴<br>- 플러그인 다양 | - 선언형 배포 구조 불가능<br>- Kubernetes 연동 시 직접 `kubectl` 또는 Helm 스크립팅 필요<br>- GitOps 방식과 호환 어려움 |
| **② GitHub Actions / CircleCI 단독 사용** | - GitHub와의 강력한 통합<br>- YAML 기반의 직관적인 선언형 구성<br>- 초보자 친화적 | - 복잡한 멀티 스테이지 빌드/배포에는 한계<br>- 이미지 푸시 후 직접 `kubectl` 스크립팅이 필요<br>- GitOps 방식 아님 |
| **③ GitHub Actions + Jenkins** | - GitHub에서 PR 이벤트로 Jenkins를 쉽게 트리거 가능<br>- CI 로직 분산 가능 | - 파이프라인이 복잡해지고 유지보수가 어려움<br>- 여전히 CD는 직접 구현해야 함 |
| **④ GitHub Actions / CircleCI + ArgoCD** | - GitOps 방식의 배포는 가능<br>- CI 구성도 비교적 단순 | - 커스텀 빌드 작업이 복잡하거나 외부 플러그인이 필요한 경우 대응력 부족<br>- ArgoCD와 동기화할 이미지 태그 변경이 까다로움 |
| **⑤ Jenkins + ArgoCD (IMHR 선택)** | - 유연한 CI 구성 가능 (Jenkins)<br>- GitOps 기반 선언형 CD 구조 (ArgoCD)<br>- 이미지 생성 → 배포 브랜치 수정 → Git 연동 → 자동 배포로 이어지는 완전 자동화 가능 | - Jenkins 설정이 복잡할 수 있음<br>- 인프라 구성에 시간이 다소 소요됨 |


### ✅ IMHR 프로젝트에서 Jenkins + ArgoCD를 선택한 이유

1. **빌드 단계의 유연함 확보**  
   - Jenkins를 통해 복잡한 빌드, 테스트, 이미지 버전 태그 관리, 비밀 설정 등을 자유롭게 구성 가능

2. **배포는 Git 기반으로 안정성 확보**  
   - ArgoCD는 `deploy/argo/cd` 브랜치만 감시하며, Git 변경 사항에 따라 배포를 자동으로 수행 → 운영 안정성 확보

3. **Blue/Green 배포에 최적화된 구조**  
   - Argo Rollouts와 함께 사용하여 트래픽 분산, 롤백 등 고급 배포 전략을 안전하게 적용 가능

4. **명확한 책임 분리와 유지보수 용이**  
   - Jenkins → CI 역할만 집중  
   - ArgoCD → CD 및 상태 관리에 집중  
   - 문제 발생 시 어느 단계에서의 문제인지 빠르게 파악 가능


이러한 이유로, IMHR 프로젝트는 **Jenkins + ArgoCD 조합을 통해 커스터마이징이 용이한 CI 환경과, 선언형으로 관리되는 안전한 CD 환경을 모두 확보**하였습니다.

<hr/>

## 1.3 전체 파이프라인 흐름도

IMHR 프로젝트의 CI/CD 파이프라인은 **"PR 발생 → Jenkins CI 수행 → Docker 이미지 생성 및 배포 브랜치 YAML 수정 → ArgoCD가 이를 감지하고 배포"**라는 구조로 구성되어 있습니다.  
이를 통해 **개발자가 Pull Request만 생성해도 운영 환경까지 자동으로 연동되는 GitOps 기반 배포 라인**이 구현됩니다.


#### ✅ 전체 단계 요약

1. **개발자가 GitHub에 Pull Request 생성**
2. **GitHub Webhook을 통해 Jenkins 파이프라인 트리거**
3. **Jenkins에서 다음 단계 수행**
   - 소스 코드 클론 (main 브랜치)
   - Gradle 빌드 (`.jar` 생성)
   - Docker 이미지 빌드 및 Docker Hub로 푸시
   - `deploy/argo/cd` 브랜치 체크아웃
   - `backend-rollout.yml` 파일 내 이미지 태그 업데이트
   - GitHub에 배포 브랜치(`deploy/argo/cd`) 푸시
4. **ArgoCD가 변경된 배포 브랜치를 감지하여 자동 Sync 수행**
5. **Kubernetes에 Blue/Green 방식으로 새로운 버전 배포**


#### 🧭 파이프라인 흐름도

```plaintext
[1] 개발자 PR 생성
        ↓ (Webhook)
[2] GitHub → Jenkins 트리거
        ↓
[3] Jenkins
    ├─ Git 클론 (main)
    ├─ Gradle 빌드 → .jar 생성
    ├─ Docker 이미지 빌드
    ├─ Docker Hub 푸시 (예: imhrkr/imhr-backend:1.193)
    ├─ deploy/argo/cd 브랜치 checkout
    ├─ backend-rollout.yml 이미지 태그 수정
    └─ Git push (deploy/argo/cd)
        ↓
[4] ArgoCD
    ├─ Git 변경 감지
    └─ K8s Rollout 자동 Sync (Blue/Green 방식)
        ↓
[5] 신규 버전 서비스 운영 시작
```

이러한 CI/CD 구조를 통해, IMHR 프로젝트는 **코드 변경부터 운영 반영까지의 과정을 자동화하고, 운영 리스크를 최소화하며, 효율적인 협업 체계를 구축**하였습니다.

<hr/>

## 1.4 Blue/Green 배포 (Argo Rollouts 기반)

IMHR 프로젝트에서는 **서비스 무중단 배포와 안정성 확보**를 위해  
Argo Rollouts를 활용한 **Blue/Green 배포 전략**을 적용하였습니다.  
이 방식은 신규 버전이 실서비스에 영향을 주지 않도록 사전 테스트를 가능하게 하며,  
문제 발생 시 빠르게 이전 버전으로 복귀할 수 있도록 설계되었습니다.


#### ✅ Blue/Green 배포란?

- **Blue**(운영 중인 버전)과 **Green**(신규 배포 버전)을 동시에 유지
- Green 버전을 preview 상태로 먼저 띄우고, 문제없을 경우 운영 트래픽을 전환
- 이슈 발생 시 운영 트래픽을 Blue로 즉시 복귀시킬 수 있음


#### ✅ IMHR 프로젝트에서 Blue/Green 방식을 선택한 이유

| 항목 | 설명 |
|------|------|
| **배포 안정성** | 운영 중인 Blue 인스턴스를 그대로 유지하면서 새로운 Green 버전을 검증할 수 있어 장애 발생 가능성을 최소화 |
| **확실한 롤백 보장** | 문제가 발생하면 단순히 트래픽만 다시 Blue로 돌리면 되므로 롤백이 쉽고 빠름 |
| **단순한 배포 흐름** | Rolling Update나 Canary처럼 세밀한 분할 없이 전체 전환이므로 로직과 트래픽 전략이 단순 |
| **Argo Rollouts와의 높은 호환성** | Rollout 리소스에서 previewService, activeService만 정의하면 Blue/Green 전략을 손쉽게 구현 가능 |

※ Rolling Update나 Canary 배포 방식은 부분적으로 점진 배포를 시도하지만,  
운영 중인 시스템에 영향을 줄 수 있으며 설정과 모니터링이 더 복잡해질 수 있습니다.  
IMHR 프로젝트는 초기 단계의 안정성과 빠른 전환을 고려해 Blue/Green을 선택했습니다.


#### ✅ Argo Rollouts 구성 방식

- `kind: Rollout` 리소스를 사용하여 `template`, `strategy` 등을 정의
- `blueGreen.strategy` 항목을 통해 다음을 설정:
  - `activeService`: 현재 운영 트래픽을 받는 서비스
  - `previewService`: 신규 버전이 연결되는 테스트용 서비스
- 배포 이후 ArgoCD UI 또는 CLI를 통해 Promote(전환) 수행


#### 🧭 실제 배포 흐름 예시

```plaintext
[1] Jenkins → backend 이미지 빌드 및 Docker Hub에 Push
        ↓
[2] Jenkins → backend-rollout.yml 내 image tag 수정 후 Git Push
        ↓
[3] ArgoCD → Git 변경 감지 → Rollout 리소스 업데이트
        ↓
[4] Kubernetes → Green 버전 Pod 생성 → previewService에 연결
        ↓
[5] 운영자가 테스트 후 Promote 수행
        ↓
[6] activeService로 트래픽 전환 → 신규 버전 운영 시작
```

#### 📌 Blue/Green 배포 도입 효과
- **운영 중단 없는 안전한 배포**
- **새 버전에 대한 사전 테스트 가능**
- **단순하고 예측 가능한 롤백 구조**
- **프로젝트 초기 안정성 중심 운영에 적합**

IMHR 프로젝트는 Blue/Green 배포를 통해 안전하고 신뢰할 수 있는 배포 환경을 구축하였으며, Argo Rollouts를 활용하여 이 과정을 선언형으로 자동화했습니다.

<hr/>

## 1.5 장애 대응 및 롤백 전략

IMHR 프로젝트에서는 **안정적인 서비스 운영**을 위해  
배포 실패 또는 예기치 못한 오류 발생 시 신속하게 대응할 수 있는  
**자동/수동 롤백 체계와 배포 이력 추적 구조**를 구축하였습니다.


#### ✅ 장애 대응 시나리오

- 신규 버전 배포 후 서비스 응답 이상, 오류 로그 급증, 기능 동작 불가 등의 문제가 발생할 수 있음
- 이러한 경우, 운영자는 **기존 버전(Blue)으로 빠르게 복귀**할 수 있어야 함
- CI/CD 파이프라인과 ArgoCD 구조는 이러한 복귀가 용이하도록 설계되어 있음


#### ✅ 롤백 전략

1. **ArgoCD 기반 수동 롤백**
   - ArgoCD UI 또는 CLI를 통해 이전 Revision을 선택하여 손쉽게 롤백 가능
   - Git 리포지토리 내 YAML 정의가 버전 이력으로 남기 때문에  
     이전 상태를 그대로 복원 가능

2. **Git 커밋 기반 되돌리기**
   - Jenkins가 YAML 파일에 기록한 image tag 변경 내역은 Git 커밋으로 남음
   - 이전 커밋으로 `git revert` 또는 `git checkout` 후 재배포하면  
     문제 없는 이전 상태로 신속 복구 가능

3. **운영 중인 Blue 인스턴스 유지**
   - Blue/Green 구조 상, Green 버전의 문제가 발생해도  
     기존 Blue 서비스는 그대로 유지되어 트래픽 복귀가 즉시 가능
   - promote 이전까지 preview 환경에서 충분한 테스트 후 운영 전환


#### ✅ 자동화된 사전 대비책

- **필요시 배포 전 Preview 단계에서의 사전 검증**  
  운영 트래픽을 전환하기 전에 previewService에서 신규 버전 테스트 진행

- **운영 중 Rollout 상태 모니터링**  
  ArgoCD에서 Sync 상태, Health 체크 등을 통해 배포 상태를 실시간 확인 가능

- **정확한 이미지 태그 관리**  
  Jenkins에서 빌드 번호 기반 태깅(`1.${BUILD_NUMBER}`)을 사용하여  
  배포된 이미지가 어떤 커밋/빌드에서 생성되었는지 명확히 추적 가능


#### 📌 장애 대응 및 롤백 설계 효과

- 문제 발생 시 수분 내로 복귀 가능 (운영 중단 최소화)
- 모든 배포 내역이 Git 이력과 함께 관리되어 투명성 확보
- 배포 구조가 단순하고 명확해, 비전문가도 UI 상에서 롤백 수행 가능


IMHR 프로젝트는 이러한 체계를 통해 **안정성과 민첩성을 모두 갖춘 배포 환경**을 구현하였으며,  
예측 불가한 운영 장애에도 효과적으로 대응할 수 있도록 대비하고 있습니다.