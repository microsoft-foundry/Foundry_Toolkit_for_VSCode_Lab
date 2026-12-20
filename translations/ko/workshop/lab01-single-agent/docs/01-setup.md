# 설정: 확장, 프로젝트 및 모델

⏱️ ~15분

이 모듈에서는 Foundry Toolkit 확장을 설치하고 확인한 다음, Foundry 프로젝트를 만들거나 연결하고 에이전트가 사용할 모델을 배포합니다.

## 1단계: Foundry Toolkit 설치

**VS Code용 Foundry Toolkit** 은 이 워크숍의 기본 확장입니다. 프로젝트 생성, 모델 배포, 에이전트 스캐폴딩, 로컬 테스트 (Agent Inspector), 클라우드 배포를 모두 VS Code에서 제공합니다.

1. VS Code를 열고 `Ctrl+Shift+X`를 눌러 <strong>확장</strong> 패널을 엽니다.
2. **Foundry Toolkit**을 검색합니다.
3. **VS Code용 Foundry Toolkit**(게시자: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`)을 설치합니다.
4. 설치 후 **Foundry Toolkit** 아이콘이 활동 표시줄(왼쪽 사이드바)에 나타납니다.

> *참고: 이전 버전의 확장에서는 활동 표시줄에 "AI TOOLKIT"이 표시될 수 있습니다. 기능은 동일합니다.*

![VS Code 활동 표시줄에서 Foundry Toolkit 아이콘을 선택한 모습. 사이드바에 내 리소스가 표시됨 (프로젝트와 Models, Agents, Tools, Knowledge 및 Evaluations) 및 개발자 도구](../../../../../translated_images/ko/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2단계: 액세스 권한에 따라 설정

> **사용할 경로 선택:** 아래에서 설정에 맞는 섹션을 펼치세요. 다음 중 <strong>하나의</strong> 경로만 완료하면 됩니다.

<details>
<summary><strong>🅰️ 경로 A - Azure 클라우드 (Azure 구독 필요)</strong></summary>

### Azure CLI

1. 다음에서 설치합니다 [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. 확인: `az --version` (2.80.0 이상이어야 합니다).
3. 로그인: `az login`

### 인증 옵션

[Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/)은 [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview)을 사용합니다. 이 인증 정보는 여러 인증 방법을 순서대로 시도합니다. 환경에 맞는 방법을 선택하세요:

#### 옵션 1: VS Code 계정 (워크숍에 권장)
1. VS Code 왼쪽 아래 모서리에 있는 <strong>계정</strong> 아이콘 (사람 실루엣) 을 클릭합니다.
2. **Microsoft Foundry를 사용하려면 로그인**(또는 **Azure로 로그인**)을 선택합니다.
3. 브라우저가 열리면 구독에 액세스할 수 있는 Azure 계정으로 로그인합니다.
4. VS Code로 돌아갑니다. 왼쪽 아래에 계정 이름이 표시되어야 합니다.

#### 옵션 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 옵션 3: 서비스 주체 (엔터프라이즈/CI)
제한된 환경 또는 CI/CD 파이프라인의 경우, 다음에서 환경 변수를 설정합니다 `.env` 파일:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **작동 `DefaultAzureCredential` 방식:** 먼저 환경 변수를 시도하고, 그다음 관리 ID, VS Code 로그인, Azure CLI 순으로 시도하여 처음 성공하는 방법을 사용합니다. 자세한 내용은 다음을 참조하세요 [자격 증명 체인 문서](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. 설치: `winget install microsoft.azd` (Windows) 또는 다음을 참조하세요 [설치 문서](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. 확인: `azd version`
3. 로그인: `azd auth login`

### Docker Desktop (선택 사항)

Docker는 컨테이너를 로컬에서 빌드하려는 경우에만 필요합니다. Foundry 확장이 배포 중 빌드를 자동으로 처리합니다.

1. 다음에서 설치합니다 [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. 확인: `docker info`

### Azure 구독 및 RBAC

1. 다음에 로그인합니다 [portal.azure.com](https://portal.azure.com).
2. 다음으로 이동합니다 <strong>구독</strong> 을 선택하고 최소 하나가 다음 상태인지 확인합니다 <strong>활성</strong>.
3. 다음을 기록해 두세요 **구독 ID** 는 모듈 01에서 필요합니다.

![Azure Portal의 구독 창에 활성 구독과 구독 ID가 표시된 모습](../../../../../translated_images/ko/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC 시나리오 표

[호스팅된 에이전트](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 배포에는 **데이터 작업** 권한이 필요하며, 표준 Azure `Owner` 및 `Contributor` 역할에는 **포함되어 있지** 않습니다. 아래 표를 사용하여 필요한 역할을 확인하세요:

| 시나리오 | 필요한 역할 | 할당 위치 |
|----------|---------------|----------------------|
| 새 Foundry 프로젝트 만들기 | **Azure AI Owner** Foundry 리소스에 | Azure Portal의 Foundry 리소스 |
| 기존 프로젝트에 배포 (새 리소스) | **Azure AI Owner** + **Contributor** 구독에 | 구독 + Foundry 리소스 |
| 완전히 구성된 프로젝트에 배포 | **Reader** 계정에 + **Azure AI User** 프로젝트에 | Azure Portal의 계정 + 프로젝트 |
| 로컬 테스트만 (배포 없음) | **Azure AI User** 프로젝트에 | Azure Portal의 프로젝트 |

> **핵심 사항:** Azure `Owner` 및 `Contributor` 역할은 다음만 포함합니다 <em>관리</em> 권한 (ARM 작업). 다음이 필요합니다 [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (이상) 다음과 같은 *데이터 작업* 에 필요한 `agents/write` 에이전트를 만들고 배포하는 데 필요한 권한입니다.

## Foundry 프로젝트에 연결하거나 만들기

![VS Code 명령 팔레트의 Foundry Toolkit 명령](../../../../../translated_images/ko/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. `Ctrl+Shift+P`를 누릅니다 → **Foundry Toolkit: Create Project**를 입력합니다 → 항목을 선택합니다.
2. 드롭다운에서 **Azure 구독** 을 선택합니다.
3. **리소스 그룹**을 선택하거나 만듭니다 (예: `rg-hosted-agents-workshop`).
4. 호스팅된 에이전트를 지원하는 <strong>지역</strong>을 선택합니다: `East US`, `West US 2`, 또는 `Sweden Central`. [지역 가용성](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability)을 참조하세요.
5. 프로젝트 이름을 입력합니다 (예: `workshop-agents`).
6. 프로비저닝이 완료될 때까지 2~5분 기다립니다. VS Code에 진행 알림이 표시됩니다.
7. 완료되면 프로젝트가 **Foundry Toolkit** 사이드바의 **내 리소스**.

![내 리소스 아래에 프로젝트와 Models 및 Agents 노드가 표시된 Foundry Toolkit 사이드바](../../../../../translated_images/ko/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## 모델 배포 및 RBAC 할당

호스팅된 에이전트가 응답을 생성하려면 AI 모델이 필요합니다.

#### 모델 선택 매트릭스
요구 사항에 따라 여러 모델 계층 중에서 선택할 수 있습니다:

| 모델 | 적합한 용도 | 비용 | 참고 |
|-------|----------|------|-------|
| `gpt-4.1` | 품질이 높고 섬세한 응답 | 높음 | 최상의 결과, 최종 테스트에 권장 |
| `gpt-4.1-mini/gpt-5-mini` | 빠른 반복 작업, 낮은 비용 | 낮음 | 워크숍 개발 및 빠른 테스트에 적합 |
| `gpt-4.1-nano` | 경량 작업 | 최저 | 가장 비용 효율적이지만 응답이 더 단순함 |

1. `Ctrl+Shift+P`를 누릅니다 → **Foundry Toolkit: Open Model Catalog**를 선택합니다 (또는 사이드바에서 **개발자 도구** → <strong>검색</strong> 아래의 **Model Catalog**를 클릭합니다).
2. 카탈로그에서 **gpt-4.1**을 검색합니다.
3. **OpenAI GPT-4.1-mini**(또는 더 높은 품질을 원하면 `gpt-5-mini`)을 찾아 <strong>배포</strong>를 클릭합니다.

![Microsoft Foundry에 배포할 수 있는 gpt-4.1 모델이 표시된 모델 카탈로그](../../../../../translated_images/ko/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. 배포 구성에서:
   - **배포 이름:** 기본값을 유지하거나 사용자 지정 이름을 입력합니다. **이 이름을 기억해 두세요.**
   - **대상:** 을 선택합니다 **Foundry Toolkit에 배포** → 프로젝트를 선택합니다.
5. <strong>배포</strong>를 클릭하고 1~3분 기다립니다.

> **권장 사항:** 사용하세요 `gpt-4.1-mini/gpt-5-mini` 워크숍에서는 빠르고 저렴하며 좋은 결과를 제공하는 모델을 사용하세요.

### 값을 기록해 두세요

배포 후 다음 두 값을 기록해 두세요 (모듈 03에서 필요합니다):

| 값 | 찾는 위치 |
|-------|-----------------|
| **프로젝트 엔드포인트** | 사이드바에서 프로젝트를 클릭하면 세부 정보 보기에 URL이 표시됩니다 (예: `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **모델 배포 이름** | 프로젝트를 펼치고 → **Models** → 배포한 모델 옆의 이름 (예: `gpt-4.1-mini/gpt-5-mini`) |

### RBAC 역할 할당

> ⚠️ **가장 자주 놓치는 단계입니다.** 올바른 역할이 없으면 모듈 05의 배포가 실패합니다.

#### 어떤 역할이 필요한가요?
시나리오에 따라 다음 역할 조합이 필요합니다:

| 시나리오 | 필요한 역할 | 할당 위치 |
|----------|---------------|----------------------|
| 새 Foundry 프로젝트 만들기 | **Azure AI Owner** Foundry 리소스에 | Azure Portal의 Foundry 리소스 |
| 기존 프로젝트에 배포 (새 리소스) | **Azure AI Owner** + **Contributor** 구독에 | 구독 + Foundry 리소스 |
| 완전히 구성된 프로젝트에 배포 | **Reader** 계정에 + **Azure AI User** 프로젝트에 | Azure Portal의 계정 + 프로젝트 |

**핵심 사항:** Azure `Owner` 및 `Contributor` 역할은 다음만 포함합니다 <em>관리</em> 권한입니다. 다음이 필요합니다 **Azure AI User** (이상) 다음과 같은 *데이터 작업* 에 필요한 `agents/write` 에이전트를 만들고 배포하는 데 필요한 권한입니다.

1. 엽니다 [portal.azure.com](https://portal.azure.com).
2. 다음을 검색합니다 **Foundry 프로젝트** 이름 → 유형이 다음인 결과를 클릭합니다 **"Foundry Toolkit project"** (상위 계정이 아닙니다).
3. 왼쪽 탐색 메뉴에서 **액세스 제어 (IAM)**를 클릭합니다.
4. **+ 추가** → **역할 할당 추가**를 클릭합니다.
5. **역할 탭:** 을 검색합니다 **Azure AI User**, 를 선택하고 <strong>다음</strong>.
6. **구성원 탭:** 을 선택합니다 **사용자, 그룹 또는 서비스 주체** → 클릭 **+ 구성원 선택** → 자신을 찾아 선택 → 클릭 <strong>선택</strong>.
7. **검토 + 할당**을 클릭합니다 → **검토 + 할당**을 다시 클릭합니다.
8. **전파될 때까지 1~2분 기다립니다** 전파를 기다립니다.

> **이 역할이 필요한 이유?** Azure `Owner`/`Contributor` 는 관리 권한만 부여합니다. **Azure AI User** 역할은 `agents/write` 에이전트를 만들고 배포하는 데 필요한 데이터 작업 권한을 부여합니다. 다음을 참조하세요 [Foundry RBAC 문서](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal의 액세스 제어 IAM 페이지에 Azure AI User 역할 할당이 표시된 모습](../../../../../translated_images/ko/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ 경로 B - 로컬 / 무료 티어 (Azure 구독 불필요)</strong></summary>

### Foundry Local

Foundry Local을 사용하면 클라우드 계정 없이 자신의 컴퓨터에서 AI 모델을 실행할 수 있습니다. 다음과 같이 모델 카탈로그를 통해 Foundry Toolkit에서 Foundry Local 모델에 액세스할 수 있습니다:

1. Foundry Toolkit 확장으로 이동합니다.
2. Foundry Toolkit 탐색 메뉴에서 다음으로 이동합니다 **개발자 도구** > 를 선택하고 **Model Catalog**
3. 새 창에서 선택합니다 <strong>로컬</strong> 탐색 모음에서. 
4. 아래로 스크롤하여 **Phi 4 Mini,** 를 찾고 **추가 버튼** 을 클릭하면 모델을 다운로드 중이라는 팝업이 표시됩니다.
5. 모델이 다운로드되면 다음 단계로 진행할 수 있습니다.

</details>

### ✅ 확인 사항


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit"에서 사용 가능한 명령이 표시됨
- [ ] Foundry Toolkit 확장이 설치되고 오류 없이 사이드바가 로드됨
- [ ] VS Code가 열리고 정상적으로 실행됨
- [ ] `python --version` 3.12 이상이 표시됨
- [ ] VS Code 활동 표시줄에 Foundry Toolkit 아이콘이 표시됨
- [ ] **경로 A:** `az login` 가 성공하고 구독 상태가 활성임
- [ ] **경로 B:** Foundry Local이 실행 중임 (`foundry local status`)
- [ ] **경로 A:** Foundry 프로젝트가 사이드바에 표시되고, 모델이 배포되었으며, Azure AI User 역할이 할당됨
- [ ] **경로 B:** 모델을 포함한 Foundry Local이 실행 중임
- [ ] 다음을 기록해 두었습니다 <strong>엔드포인트</strong> 및 **모델 배포 이름**



**이전:** [00 - 사전 요구 사항](00-prerequisites.md) · **다음:** [02 - 호스팅된 에이전트 만들기 →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->