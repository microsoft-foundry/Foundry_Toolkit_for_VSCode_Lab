# 모듈 5 - Foundry Agent Service에 배포

⏱️ ~10분

> ⚠️ **경로 B 사용자:** 이 모듈에는 Foundry 구독이 필요합니다. Foundry Local을 사용 중이라면 다음으로 건너뛰세요 [모듈 07 - 요약](07-summary.md). 로컬 개발 워크플로를 성공적으로 완료했습니다!

이 모듈에서는 로컬에서 테스트한 에이전트를 Microsoft Foundry에 **호스팅 에이전트**. 배포합니다. 배포 과정에서 컨테이너 이미지를 빌드하고 Azure Container Registry에 푸시한 다음, Foundry의 관리형 인프라에서 에이전트를 시작합니다.

### 배포 파이프라인

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 필수 구성 요소 확인

배포하기 전에 다음을 확인하세요:

- [ ] 에이전트가 다음의 로컬 시나리오 3개를 모두 통과함 [모듈 04](04-test-locally.md)
- [ ] 프로젝트 수준에서 **Azure AI User** 역할이 할당되어 있음 ([모듈 01, RBAC 할당](01-setup.md#deploy-a-model--assign-rbac))
- [ ] VS Code에서 Azure에 로그인되어 있음 (계정 아이콘에 사용자 이름이 표시됨)

---

## 1단계: 배포 시작

### 옵션 A: Agent Inspector에서 배포 (권장)

Agent Inspector가 열려 있다면 (테스트 중):
1. 오른쪽 위의 <strong>배포</strong> 버튼을 클릭하세요 (클라우드 아이콘 ↑).

### 옵션 B: 명령 팔레트에서 배포

1. 누르세요 `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 2단계: 배포 구성

마법사에서 다음 정보를 입력하라는 메시지가 표시됩니다:

![프로젝트 구성](../../../../../translated_images/ko/05-foundry-project-setup.ca6ad16a6484e054.webp)

| 항목 | 선택 항목 |
|--------|-----------|
| <strong>구독</strong> | Azure 구독 |
| **대상 프로젝트** | Foundry 프로젝트 (예: `workshop-agents`) |

에이전트를 구성하려면 <strong>다음</strong> 을 클릭하세요.

![기본 구성](../../../../../translated_images/ko/05-configure-basics.4d5f3d6b0d96f033.webp)

| 항목 | 선택 항목 |
|--------|-----------|
| **배포 방법** | 컨테이너 |
| **컨테이너 레지스트리** | **기본 ACR** (Microsoft Foundry에서 자동으로 생성하고 관리합니다) |
| **배포 대상** | 새 에이전트 (이름, `executive-summary-agent`) |

에이전트를 검토하고 배포하려면 <strong>다음</strong> 을 클릭하세요.

![검토 및 배포](../../../../../translated_images/ko/05-review-deploy.12b449d426bff886.webp)

| 항목 | 선택 항목 |
|--------|-----------|
| **CPU 및 메모리** | **CPU 코어 0.5개, 메모리 1.0Gi** (기본값 - 워크숍에 충분한 용량) |

---

## 3단계: 배포 및 모니터링

1. 클릭하세요 <strong>배포</strong>.
2. 다음을 확인하세요 <strong>출력</strong> 창에서 (선택하세요 **Microsoft Foundry** 드롭다운에서).
3. 배포는 다음 단계를 거칩니다:
   - **Docker 빌드** - Dockerfile에서 컨테이너를 빌드합니다
   - **Docker 푸시** - 이미지를 ACR에 푸시합니다 (첫 배포에는 1~3분 소요)
   - **에이전트 등록** - Foundry에서 호스팅 에이전트를 생성합니다
   - **컨테이너 시작** - 시스템 관리 ID를 사용해 시작합니다

4. 완료되면 알림이 표시됩니다:
   > **executive-summary-agent가 성공적으로 배포되었습니다.** `View logs` `Run agent`

5. 클릭하세요 **에이전트 실행** 을 클릭하여 Agent Playground를 여세요.

![Agent Playground에 Running 상태로 표시된 배포 성공 화면](../../../../../translated_images/ko/05-deployed-asset.b59e6a5eef31c0b1.webp)

### 배포 상태 값

| 상태 | 의미 |
|--------|---------|
| **실행 중** | 컨테이너가 준비되어 에이전트가 응답 중 |
| **보류 중** | 컨테이너 시작 중 - 30~60초 기다리세요 |
| <strong>실패</strong> | 로그 확인 (아래의 문제 해결을 참조하세요) |

---

## 일반적인 배포 오류

| 오류 | 근본 원인 | 해결 방법 |
|-------|-----------|-----|
| `agents/write` 권한 거부 | 누락됨 **Azure AI User** 프로젝트 수준 역할 | [모듈 01, RBAC 할당](01-setup.md#deploy-a-model--assign-rbac) |
| Docker가 실행되고 있지 않음 | Docker Desktop이 시작되지 않음 | Docker Desktop을 시작하고 → 상태를 확인하세요 `docker info` |
| ACR 권한 부여 | 관리 ID가 이미지를 가져올 수 없음 | 참조하세요 [모듈 08 - 문제 해결](08-troubleshooting.md) |

---

### ✅ 확인 지점

- [ ] 오류 없이 배포 완료
- [ ] Foundry Toolkit 사이드바에서 프로젝트 아래의 **호스팅 에이전트** 탭을 클릭하면 에이전트가 표시됨 <strong>에이전트</strong> 를 클릭하세요
- [ ] 컨테이너 상태가 다음으로 표시됨 **실행 중**
- [ ] 에이전트 세부 정보와 엔드포인트 URL이 표시된 Agent Playground 탭이 열림

---

**이전:** [04 - 로컬에서 테스트](04-test-locally.md) · **다음:** [06 - Playground에서 확인 →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->