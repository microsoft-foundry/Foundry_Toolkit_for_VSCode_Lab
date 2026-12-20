# 모듈 6 - Foundry Agent Service에 배포

⏱️ ~약 10분

이 모듈에서는 로컬에서 테스트한 다중 에이전트 워크플로를 [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 의 **호스팅 에이전트**. 로 배포합니다. 배포 과정에서 Docker 컨테이너 이미지를 빌드해 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)에 푸시하고 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **실습 01과의 주요 차이점:** 배포 과정은 동일합니다. Foundry는 다중 에이전트 워크플로를 단일 호스팅 에이전트로 취급합니다. 복잡한 로직은 컨테이너 내부에 있지만, 배포 표면은 동일한 `/responses` 엔드포인트입니다.

### 배포 파이프라인

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## 사전 요구 사항 확인

배포하기 전에 아래 항목을 모두 확인하세요.

1. **에이전트가 로컬 스모크 테스트를 통과함:**
   - 다음에서 스모크 테스트 두 가지를 모두 완료했습니다: [모듈 5](05-test-locally.md) 워크플로에서 간격 카드와 Microsoft Learn URL이 포함된 완전한 출력이 생성되었습니다.

2. **다음 역할이 있습니다: [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 역할** (배포하려면 최소한 다음 역할이 필요합니다: **Foundry Project Manager** 프로젝트 범위에서):

   > **참고:** Foundry RBAC 역할의 이름이 최근 변경되었습니다. **Foundry User**, **Foundry Owner**, 및 **Foundry Project Manager** 는 이전에 각각 Azure AI User, Azure AI Owner, Azure AI Project Manager라는 이름이었습니다. 역할 ID와 권한은 변경되지 않았습니다.

   - 다음에서 확인하세요: [Azure Portal](https://portal.azure.com) → Foundry <strong>프로젝트</strong> 리소스 → **액세스 제어 (IAM)** → **역할 할당** → 다음을 확인합니다: **Foundry User** (이상 역할이) 계정에 지정되어 있는지 확인합니다.

3. **VS Code에서 Azure에 로그인되어 있음:**
   - VS Code 왼쪽 아래의 계정 아이콘을 확인하세요. 계정 이름이 표시되어야 합니다.

4. **`agent.yaml` 에 올바른 값이 설정되어 있음:**
   - 열어서 `PersonalCareerCopilot/agent.yaml` 다음을 확인합니다:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` 은 <strong>포함되지</strong> 않습니다. Foundry가 런타임에 이를 주입합니다. 선언해야 하는 항목은 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 뿐입니다.

5. **`requirements.txt` 에 올바른 버전이 설정되어 있음:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1단계: 배포 시작

### 옵션 A: Agent Inspector에서 배포 (권장)

F5 키를 눌러 에이전트를 실행하고 Agent Inspector를 열어 둔 경우:

1. Agent Inspector 패널의 **오른쪽 위** 모서리를 확인합니다.
2. 버튼을 <strong>배포</strong> 클릭합니다 (위쪽 화살표가 있는 클라우드 아이콘 ↑).
3. 배포 마법사가 열립니다.

![배포 버튼이 표시된 Agent Inspector 오른쪽 위 모서리 (클라우드 아이콘)](../../../../../translated_images/ko/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### 옵션 B: 명령 팔레트에서 배포

1. 키를 눌러 `Ctrl+Shift+P` 를 엽니다: **명령 팔레트**.
2. 다음을 입력합니다: **Foundry Toolkit: Deploy Hosted Agent** 를 선택합니다.
3. 배포 마법사가 열립니다.

---

## 2단계: 배포 구성

### 2.1 대상 프로젝트 선택

1. 드롭다운에 Foundry 프로젝트가 표시됩니다.
2. 워크숍 내내 사용한 프로젝트를 선택합니다 (예: `workshop-agents`).

### 2.2 컨테이너 에이전트 파일 선택

1. 에이전트 진입점을 선택하라는 메시지가 표시됩니다.
2. `workshop/lab02-multi-agent/PersonalCareerCopilot/`으로 이동하여 **`main.py`**를 선택합니다.

### 2.3 리소스 구성

| 설정 | 권장 값 | 참고 |
|---------|------------------|-------|
| **배포 방법** | <strong>컨테이너</strong> (권장) 또는 <strong>코드</strong> | 컨테이너는 Docker 이미지를 빌드하고, 코드는 소스를 ZIP 파일로 업로드합니다 (미리 보기) |
| **컨테이너 레지스트리** | **기본 ACR** | Foundry가 대신 만들고 관리합니다 |
| **CPU** | `0.5` | 기본값. 다중 에이전트 워크플로는 모델 호출이/I/O 집약적이므로 CPU를 더 많이 사용할 필요가 없습니다 |
| <strong>메모리</strong> | `1.0Gi` | 기본값. 대용량 데이터 처리 도구를 추가하는 경우 늘리세요 |

---

## 3단계: 확인 및 배포

1. 마법사에 배포 요약이 표시됩니다.
2. 검토한 다음 **확인 및 배포**.
3. VS Code에서 진행 상황을 확인합니다.

### 배포 중에 진행되는 작업

VS Code의 <strong>출력</strong> 패널을 확인합니다 (드롭다운에서 "Microsoft Foundry"를 선택합니다):

1. **Docker 빌드** - 다음을 기반으로 컨테이너를 빌드합니다: `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker 푸시** - 이미지를 ACR로 푸시합니다 (첫 배포는 1~3분이 걸립니다).

3. **에이전트 등록** - Foundry가 다음을 사용하여 호스팅 에이전트를 만듭니다: `agent.yaml` 메타데이터. 에이전트 이름은 `PersonalCareerCopilot`.

4. **컨테이너 시작** - 컨테이너가 Foundry의 관리형 인프라에서 시스템 관리 ID를 사용해 시작됩니다.

> **첫 배포는 더 오래 걸립니다** (Docker가 모든 계층을 푸시하기 때문입니다). 이후 배포에서는 캐시된 계층을 재사용하므로 더 빠릅니다.

### 다중 에이전트 관련 참고 사항

- **네 에이전트가 모두 하나의 컨테이너 안에 있음.** Foundry에는 단일 호스팅 에이전트로 표시됩니다. WorkflowBuilder 그래프는 내부에서 실행됩니다.
- **MCP 호출은 외부로 나감.** 컨테이너가 다음에 연결하려면 인터넷 액세스가 필요합니다: `https://learn.microsoft.com/api/mcp`. Foundry의 관리형 인프라에서는 기본적으로 이 액세스가 제공됩니다.
- **[관리 ID](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry는 배포 시 각 호스팅 에이전트마다 **전용 에이전트별 Entra ID를** 자동으로 만듭니다. 호스팅 환경에서는 `DefaultAzureCredential` 이 값이 자동으로 해당 에이전트 ID로 확인되므로 관리 ID를 수동으로 구성할 필요가 없습니다.

---

## 4단계: 배포 상태 확인

1. 다음을 엽니다: **Foundry Toolkit** 사이드바 (활동 표시줄에서 Foundry Toolkit 아이콘을 클릭합니다).
2. 다음에서 프로젝트 아래에 있는 **내 리소스**, 를 클릭하고 <strong>에이전트</strong>, 를 클릭한 다음 **호스팅 에이전트** 탭을 선택합니다.
3. **PersonalCareerCopilot**(또는 사용 중인 에이전트 이름)을 클릭합니다.
4. 그러면 **호스팅 에이전트 플레이그라운드가** 열리고 **세부 정보** 탭이 표시됩니다. 다음을 확인합니다: **배포 세부 정보** → <strong>상태</strong>:

![세부 정보 탭에서 열린 호스팅 에이전트 플레이그라운드. 배포 세부 정보에 에이전트 상태가 실행 중으로 표시됨](../../../../../translated_images/ko/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 상태 | 의미 |
|--------|---------|
| **active** | 에이전트가 실행 중이며 요청을 받을 준비가 됨 |
| **creating** | 컨테이너가 시작되는 중 (30~60초 기다리기) |
| **failed** | 컨테이너를 시작하지 못함 (아래의 로그 확인) |

> **참고:** 세부 정보 **탭에 "Running" 또는 "Started" 같은 레이블이 표시될 수 있지만, 기본 API 상태에서는** 을 `active`/`creating`사용합니다. 어느 쪽으로 표시되더라도 같은 상태를 의미합니다.

> **다중 에이전트 시작은 단일 에이전트보다 오래 걸립니다** 컨테이너가 시작 시 에이전트 인스턴스 4개를 생성하기 때문입니다. `creating` 최대 2분은 정상입니다.

---

## 일반적인 배포 오류 및 해결 방법

### 오류 1: 권한 거부 - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**해결 방법:** 다음 역할을 할당합니다: **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** 역할 (이전 이름은 **Azure AI User**) 이며 <strong>프로젝트</strong> 수준에서 할당합니다. 단계별 안내는 다음을 참조하세요: [모듈 8 - 문제 해결](08-troubleshooting.md) .

### 오류 2: Docker가 실행되고 있지 않음

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**해결 방법:**
1. Docker Desktop을 시작합니다.
2. "Docker Desktop is running"이 표시될 때까지 기다립니다.
3. 확인: `docker info`
4. **Windows:** Docker Desktop 설정에서 WSL 2 백엔드가 활성화되어 있는지 확인합니다.
5. 다시 시도합니다.

### 오류 3: Docker 빌드 중 pip install 실패

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**해결 방법:** 다음 항목이 `requirements.txt` 일치하는지 확인합니다:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

빌드가 계속 실패하면 Docker 네트워크가 PyPI를 차단하고 있을 수 있습니다. 다음에서 확인하세요: `docker info` 프록시 설정.

### 오류 4: 호스팅 에이전트에서 MCP 도구 실패

배포 후 Gap Analyzer에서 Microsoft Learn URL이 더 이상 생성되지 않는 경우:

**근본 원인:** 네트워크 정책이 컨테이너의 아웃바운드 HTTPS를 차단할 수 있습니다.

**해결 방법:**
1. 일반적으로 Foundry의 기본 구성에서는 문제가 발생하지 않습니다.
2. 문제가 발생하면 Foundry 프로젝트의 가상 네트워크에 아웃바운드 HTTPS를 차단하는 NSG가 있는지 확인합니다.
3. MCP 도구에는 기본 제공 대체 URL이 있으므로 에이전트는 계속 출력을 생성합니다 (실시간 URL 없이도).

---

### 확인 항목

- [ ] VS Code에서 배포 명령이 오류 없이 완료됨
- [ ] Foundry Toolkit 사이드바에서 프로젝트 아래의 **호스팅 에이전트** 탭에 에이전트가 표시됨. 다음을 클릭하면 <strong>에이전트</strong> 프로젝트 아래에 표시됩니다
- [ ] 에이전트 이름이 `PersonalCareerCopilot` (또는 선택한 이름으로 표시됨)
- [ ] 컨테이너 상태가 **Started** 또는 **Running**
- [ ] (오류가 있는 경우) 오류를 파악하고 해결 방법을 적용한 뒤 성공적으로 다시 배포함

---

**이전:** [05 - 로컬에서 테스트](05-test-locally.md) · **다음:** [07 - 플레이그라운드에서 확인 →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->