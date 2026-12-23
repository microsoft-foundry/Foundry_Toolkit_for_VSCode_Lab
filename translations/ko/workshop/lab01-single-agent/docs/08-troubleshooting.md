# 모듈 8 - 문제 해결

이 모듈은 일반적인 문제를 해결하기 위한 참고 안내서입니다. 북마크해 두고 문제가 생기면 다시 확인하세요.

---

## 1. 권한 오류

### 1.1 `agents/write` 권한 거부

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**근본 원인:** 누락된 `Azure AI User` 역할이 <strong>프로젝트</strong> 수준입니다. 이는 #첫 번째 워크숍 오류입니다.

**해결 방법:**
1. 열기 [portal.azure.com](https://portal.azure.com).
2. Foundry에서 검색 <strong>프로젝트</strong> 이름 → 유형이 다음인 결과를 클릭 **"Microsoft Foundry project"** (상위 계정이 아님).
3. **액세스 제어 (IAM)** → **+ 추가** → **역할 할당 추가**.
4. 역할: **Azure AI User** → 다음을 클릭합니다.
5. 구성원: 본인을 선택 → 검토 + 할당 → 검토 + 할당을 클릭합니다.
6. **1~2분 기다린** → 다시 시도합니다.

> **Owner 또는/Contributor만으로는 충분하지 않은 이유:** 이러한 역할은 <em>관리</em> 작업만 허용합니다. 에이전트 작업에는 `agents/write` *데이터 작업*, 이 필요하며, 이 작업은 `Azure AI User`, `Azure AI Developer`에만 포함되어 있습니다. `Azure AI Owner`을 참조하세요. [Foundry RBAC 설명서](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` 프로비저닝 중에

**해결 방법:** 관리자에게 다음 역할을 할당해 달라고 요청하세요: **Contributor** 리소스 그룹에 할당하거나, 관리자에게 프로젝트를 만들어 달라고 요청한 다음 해당 프로젝트에 **Azure AI User** 역할을 할당받으세요.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker 오류

> Docker는 **선택 사항입니다**. Docker Desktop이 설치되어 있고 확장 프로그램이 로컬 빌드를 시도하는 경우에만 해당됩니다.

### 2.1 Docker 데몬이 실행되고 있지 않음

**해결 방법:** Docker Desktop을 시작 → "running" 상태가 될 때까지 기다림 → 다음 명령으로 확인 `docker info` → 다시 시도합니다.

### 2.2 종속성 오류로 빌드 실패

**해결 방법:** 다음 항목의 철자가 올바른지 확인하고, 먼저 로컬에서 테스트하세요: `requirements.txt` 로컬에서 먼저 테스트: `pip install -r requirements.txt`.

### 2.3 플랫폼 불일치 (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. 인증 오류

### 3.1 `DefaultAzureCredential` 에 실패합니다

**해결 방법 (다음 순서로 시도하세요):**
1. `az login` (다시 인증)
2. `az account set --subscription "<id>"` (올바른 구독)
3. VS Code → 계정 → 로그아웃 → 다시 로그인
4. 확인: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 토큰은 로컬에서 작동하지만 호스팅 환경에서는 작동하지 않음

**예상되는 동작:** 호스팅 에이전트는 사용자 자격 증명이 아니라 시스템 관리 ID를 사용합니다. 호스팅 에이전트에서 인증 오류가 발생하면 다음을 확인하세요:
- 확인 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 에서 `agent.yaml` 모델 배포 이름으로 확인됩니다 (`FOUNDRY_PROJECT_ENDPOINT` 런타임에 Foundry에서 주입합니다. 이를 선언하지 마세요 `agent.yaml`)
- 프로젝트의 관리 ID에 모델 액세스 권한이 있는지 확인하세요

---

## 4. 모델 오류

### 4.1 모델 배포를 찾을 수 없음

**해결 방법:** 이름은 **대소문자를 구분합니다**. 비교하세요 `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` Foundry 사이드바 → Models에 표시된 정확한 이름과 비교하세요.

### 4.2 예상치 못한 모델 출력

**해결 방법:** 검토하세요 `AGENT_INSTRUCTIONS` 에서 `main.py` (잘리지 않았는지)확인하세요. 다른 모델을 시도해 보세요 (`gpt-4.1` 대신 `gpt-4.1-mini`).

---

## 5. 배포 오류

### 5.1 ACR 가져오기 권한 없음

**해결 방법:** Azure Portal → Container Registry → 액세스 제어 (IAM) → 추가 **AcrPull** 역할을 Foundry 프로젝트의 관리 ID에 할당합니다.

### 5.2 에이전트가 시작되지 않음 (상태가 "Pending" 또는 "Failed"로 유지됨)

사이드바에서 컨테이너 로그를 확인하세요. 일반적인 원인은 다음과 같습니다:

| 로그 메시지 | 해결 방법 |
|-------------|-----|
| `ModuleNotFoundError` | 누락된 패키지를 다음에 추가 `requirements.txt`한 다음 재배포 |
| `ValueError: Missing required environment variables` | 다음을 확인 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 이 다음에 선언되어 있는지 `agent.yaml` 아래에 `environment_variables` 값이 지정되어 있는지 확인한 다음 재배포합니다. `FOUNDRY_PROJECT_ENDPOINT` 런타임에 Foundry에서 주입합니다 |
| `Address already in use` | 8088 포트에 바인딩하는 프로세스가 하나뿐인지 확인하세요 |

### 5.3 배포 시간 초과

**해결 방법:** 인터넷 연결을 확인하세요. 첫 배포는 >100MB를 업로드합니다. 프록시를 사용 중인가요? Docker Desktop 프록시 설정을 구성하세요.

---

## 6. 경로 B - Foundry Local

### 6.1 Foundry Local이 시작되지 않음

| 문제 | 해결 방법 |
|-------|-----|
| `foundry: command not found` | 다시 설치: `winget install Microsoft.FoundryLocal` |
| 리소스 부족 | Foundry Local에는 ~여유 RAM 4GB가 필요합니다. 다른 앱을 닫으세요. |
| 모델 다운로드 실패 | 디스크 공간 확인 (모델은 2~8GB입니다). 다시 시도: `foundry local models pull <name>` |

### 6.2 Foundry Local 모델 오류

| 문제 | 해결 방법 |
|-------|-----|
| 응답이 느림 | 정상적인 현상입니다. GPU가 없으면 로컬 모델은 CPU에서 실행됩니다. 기다려 주세요. |
| 출력 품질이 낮음 | 하드웨어가 지원한다면 더 큰 모델을 사용해 보세요. `phi-4-mini` 적절한 균형을 제공합니다. |
| 연결 거부됨 | Foundry Local이 실행 중인지 확인하세요: `foundry local status`. 필요한 경우 다시 시작하세요. |

---

## 7. 빠른 참조: RBAC 역할

| 역할 | 범위 | 권한 |
|------|-------|--------|
| **Azure AI User** | 프로젝트 | 데이터 작업: `agents/write`, `agents/read` |
| **Azure AI Developer** | 프로젝트/계정 | 데이터 작업 + 프로젝트 생성 |
| **Azure AI Owner** | 계정 | 전체 액세스 + 역할 관리 |
| **Contributor** | 구독/리소스 그룹 | 관리 작업만 (**데이터 작업** 없음) |
| **Owner** | 구독/리소스 그룹 | 관리 + 역할 할당 (**데이터 작업** 없음) |

---

## 8. 워크숍 완료 체크리스트

| # | 항목 | 모듈 |
|---|------|--------|
| 1 | 필수 구성 요소 설치 및 확인 | [00](00-prerequisites.md) |
| 2 | Foundry Toolkit 확장 프로그램 설치, 프로젝트 연결 (또는 경로 B 구성) | [01](01-setup.md) |
| 3 | 호스팅 에이전트 스캐폴드 생성 | [02](02-create-hosted-agent.md) |
| 4 | `.env` 구성 완료, 지침 작성, 종속성 설치 | [03](03-configure-and-code.md) |
| 5 | 에이전트를 로컬에서 테스트 - 기능 시나리오 3개 통과 | [04](04-test-locally.md) |
| 6 | Foundry에 배포 (경로 A만 해당) | [05](05-deploy-to-foundry.md) |
| 7 | 예외 상황/클라우드에서 안전성 테스트 통과 (경로 A만 해당) | [06](06-verify-in-playground.md) |
| 8 | 요약 검토, 다음 단계 파악 | [07](07-summary.md) |

---

**이전:** [07 - 요약](07-summary.md) · **홈:** [워크숍 README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->