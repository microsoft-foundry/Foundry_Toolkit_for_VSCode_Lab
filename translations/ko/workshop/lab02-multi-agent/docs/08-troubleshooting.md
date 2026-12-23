# 모듈 8 - 문제 해결

이 모듈에서는 멀티 에이전트 워크플로에 특화된 일반적인 오류, 해결 방법 및 디버깅 전략을 다룹니다.

## 에이전트 출력 문제

### GapAnalyzer에 “일치하는 보고서가 아직 없습니다”라는 메시지가 표시됨

**증상:** GapAnalyzer의 응답에서 “Missing Skills” 및 “Certification Gaps”가 포함된 일치하는 보고서를 붙여넣으라고 요청합니다. 이 문제는 이력서와 채용 공고를 모두 보냈는데도 발생합니다.

**원인:** JD 텍스트가 JD Agent에 전달되지 않았습니다. 다음을 사용하면 `context_mode="last_agent"`, `resume_executor` 사용자의 원래 메시지를 확인하는 유일한 실행기입니다. 만약 `RESUME_PARSER_INSTRUCTIONS` 출력에 JD 텍스트를 포함하지 않으면 JD Agent에는 분석할 JD가 없고, MatchingAgent는 적합도 점수를 계산할 수 없으며, GapAnalyzer는 의미 없는 입력을 받게 됩니다.

**진단:**

서버 로그에서 MatchingAgent 스팬을 찾습니다. 다음 내용이 포함되어 있다면:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
전달 규칙이 누락되었거나 작동하지 않는 것입니다.

**해결 방법:** 다음을 확인하세요. `RESUME_PARSER_INSTRUCTIONS` 의 `main.py` 섹션과 다음 규칙이 `[JOB DESCRIPTION PASS-THROUGH]` 에 포함되어 있는지 확인합니다.
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
또한 다음을 확인하세요. `JOB_DESCRIPTION_INSTRUCTIONS` 에 `[PARSED RESUME PASS-THROUGH]` 전달 규칙이 포함되어 있는지 확인합니다.
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
두 지침 블록 중 하나라도 스캐폴드 마법사가 만든 스텁이라면, 다음 위치의 완전한 버전으로 교체하세요. [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent가 “적합도 점수를 계산할 수 없습니다 - JD가 제공되지 않음”을 출력함

위와 근본 원인이 같습니다. MatchingAgent가 JD Agent의 출력을 받았지만 `[PARSED RESUME PASS-THROUGH]` 섹션이 누락되었거나 비어 있어 두 프로필을 비교할 수 없었습니다. 다음을 확인하세요:
1. `JOB_DESCRIPTION_INSTRUCTIONS` 에 전달 규칙이 포함되어 있음: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` 에이전트가 다음 항목을 찾도록 지시함: `[JD REQUIREMENTS]` 및 `[PARSED RESUME PASS-THROUGH]` 섹션.

두 지침 블록을 다음 위치의 완전한 버전으로 교체하세요. [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 응답이 두 번 표시됨

**증상:** GapAnalyzer 출력 (또는 전체 파이프라인 출력이) Agent Inspector 응답에 두 번 표시됩니다.

**원인:** `WorkflowBuilder` 은 들어오는 엣지에 OR 의미 체계를 사용합니다. 즉, 다운스트림 실행기는 <strong>하나의</strong> 선행 실행이 완료되는 즉시 실행됩니다. 만약 `matching_executor` 에 들어오는 엣지가 두 개라면 (하나는 `resume_executor` 에서 오고 다른 하나는 `jd_executor`)에서 오는 경우, ResumeParser가 완료될 때 한 번, JD Agent가 완료될 때 다시 한 번, 총 두 번 실행됩니다. 그러면 GapAnalyzer도 두 번 실행됩니다.

**해결 방법:** 다음을 확인하세요. `WorkflowBuilder` 그래프가 팬인 없는 엄격한 순차 파이프라인인지 확인합니다:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

불필요한 `.add_edge(resume_executor, matching_executor)` 행이 있다면 제거하세요. JD Agent 출력의 `[PARSED RESUME PASS-THROUGH]` 전달 규칙만으로도 MatchingAgent는 이력서에 접근할 수 있습니다.

---

## 환경 및 구성 문제

### 누락되었거나 잘못된 `.env` 값

파일은 `.env` 디렉터리에 있어야 하며 `PersonalCareerCopilot/` 와 같은 수준에 있어야 합니다. (예상되는 `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

내용: `.env` 경로 A - Foundry 클라우드

**경로 A - Foundry 클라우드:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**경로 B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> 두 경로 모두 `FOUNDRY_PROJECT_ENDPOINT`를 사용합니다. 값은 다릅니다. 클라우드는 `https://` Foundry 엔드포인트를 사용하고, 로컬은 `http://localhost:5273/v1`를 사용합니다. 다음을 실행하여 경로 B의 정확한 모델 별칭을 확인하세요. `foundry model list` 경로 B의 정확한 모델 별칭을 확인하세요.

> **다음 항목 찾기 `FOUNDRY_PROJECT_ENDPOINT`:** 
- 다음을 엽니다. **Foundry Toolkit** VS Code 사이드바에서 프로젝트를 마우스 오른쪽 버튼으로 클릭한 다음 **프로젝트 엔드포인트 복사**. 
- 또는 다음으로 이동합니다. [Azure Portal](https://portal.azure.com) → Foundry 프로젝트 → <strong>개요</strong> → **프로젝트 엔드포인트**.

> **다음 항목 찾기 `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit 사이드바에서 프로젝트를 펼친 다음 → <strong>모델</strong> → 배포된 모델 이름을 찾습니다. (예: `gpt-4.1-mini`).

### 환경 변수 우선순위

`main.py` 는 다음을 사용합니다. `load_dotenv(override=True)`. 즉, 다음과 같습니다:

| 우선순위 | 출처 | 둘 다 설정된 경우 우선 적용되는 값 |
|----------|--------|------------------------|
| 1 (가장 높음) | `.env` 파일 | 예 |
| 2 | 셸 / 컨테이너 환경 변수 | 동일한 키가 다음 위치에 없을 때 사용됩니다. `.env` |

로컬 개발에서는 이 때문에 `.env` 가 기준이 됩니다 (을 수정하면 `.env` 실행에 즉시 반영됩니다). 호스팅 배포에서는 Foundry가 컨테이너 수준에 환경 변수를 주입합니다. 이 실습 설정에서는 `.env` 가 배포 이미지에 포함되지 않으므로 주입된 컨테이너 값이 사용됩니다.

---

## 버전 호환성

### 패키지 버전 매트릭스

멀티 에이전트 워크플로에는 특정 패키지 버전이 필요합니다. 버전이 일치하지 않으면 런타임 오류가 발생합니다.

| 패키지 | 필수 버전 | 확인 명령 |
|---------|-----------------|---------------|
| `agent-framework-foundry` | 최신 | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | 최신 | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | 최신 | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### 일반적인 버전 오류

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### 모든 버전을 한 번에 확인

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

예상 출력:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## 배포 문제

### 배포 후 컨테이너가 시작되지 않음

1. **컨테이너 로그 확인:**
   - 다음을 엽니다. **Foundry Toolkit** 사이드바에서 프로젝트 아래의 <strong>에이전트</strong> → **Hosted Agent** 탭을 클릭한 다음 에이전트를 클릭합니다. 다음에서 <strong>상태</strong> 를 확인하고 **세부 정보** 탭을 연 다음 <strong>플레이그라운드</strong> 탭을 열어 <strong>로그</strong> 탭을 사용하여 **세션 세부 정보** 창에서 컨테이너 출력을 확인합니다.
   - Python 스택 추적 또는 모듈 누락 오류를 찾으세요.

2. **일반적인 컨테이너 시작 실패:**

   | 로그의 오류 | 원인 | 해결 방법 |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` 패키지가 누락됨 | 패키지를 추가하고 재배포 |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` 또는 `.env` 환경 변수가 설정되지 않음 | 다음을 업데이트합니다. `agent.yaml` → `environment_variables` 섹션 (호스팅) 또는 `.env` (로컬) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity가 구성되지 않음 | Foundry가 자동으로 설정합니다. 확장을 통해 배포하는지 확인하세요. |
   | `OSError: port 8088 already in use` | Dockerfile에 잘못된 포트가 노출되었거나 포트 충돌 발생 | Dockerfile에서 다음을 확인합니다. `EXPOSE 8088` 및 `CMD ["python", "main.py"]` |
   | 컨테이너가 종료 코드 1로 종료됨 | 처리되지 않은 예외가 발생함 `main()` | 먼저 로컬에서 테스트 ([모듈 5](05-test-locally.md)) 배포 전에 오류를 확인합니다 |

3. **수정 후 재배포:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent 배포** → 같은 에이전트를 선택한 다음 → 새 버전을 배포합니다.

### 배포에 너무 오래 걸림

멀티 에이전트 컨테이너는 시작 시 에이전트 인스턴스 4개를 생성하므로 시작 시간이 더 오래 걸립니다. 일반적인 시작 시간:

| 단계 | 예상 소요 시간 |
|-------|------------------|
| 컨테이너 이미지 빌드 | 1~3분 |
| 이미지를 ACR로 푸시 | 30~60초 |
| 컨테이너 시작 (단일 에이전트) | 15~30초 |
| 컨테이너 시작 (멀티 에이전트) | 30~120초 |
| 플레이그라운드에서 에이전트를 사용할 수 있음 | "Started" 후 1~2분 |

> "Pending" 상태가 5분 넘게 지속되면 컨테이너 로그에서 오류를 확인하세요.

---

## RBAC 및 권한 문제

### `403 Forbidden` 또는 `AuthorizationFailed`

다음 역할이 필요합니다. **[Foundry 사용자](https://aka.ms/foundry-ext-project-role)** Foundry 프로젝트에서 (이전 명칭은 **Azure AI 사용자** 이며 역할 ID는 변경되지 않았습니다.):

1. 다음으로 이동합니다. [Azure Portal](https://portal.azure.com) → Foundry <strong>프로젝트</strong> 리소스.
2. **액세스 제어 (IAM)** → **역할 할당**을 클릭합니다.
3. 이름을 검색하여 **Foundry 사용자** (또는 기존 이름인 **Azure AI 사용자**) 가 표시되는지 확인합니다.
4. 없는 경우: <strong>추가</strong> → **역할 할당 추가** → 다음을 검색합니다. **Foundry 사용자** → 계정에 할당합니다.

자세한 내용은 [Microsoft Foundry의 RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 문서를 참조하세요.

### 모델 배포에 액세스할 수 없음

에이전트에서 모델 관련 오류가 반환되는 경우:

1. 모델이 배포되었는지 확인합니다. Foundry 사이드바 → 프로젝트 펼치기 → <strong>모델</strong> → 다음 항목이 있는지 확인합니다. `gpt-4.1-mini` (또는 해당 모델) 의 상태가 **Succeeded**.
2. 배포 이름이 일치하는지 확인합니다. 다음을 비교하세요. `AZURE_AI_MODEL_DEPLOYMENT_NAME` 에서 `.env` (또는 `agent.yaml`) 와 사이드바에 표시된 실제 배포 이름을 비교합니다.
3. 배포가 만료된 경우 (무료 계층): 다음에서 다시 배포합니다. [모델 카탈로그](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: 모델 카탈로그 열기**).

---

## Foundry Local 문제 (경로 B)

### Foundry Local 서비스가 실행되고 있지 않음

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| 증상 | 원인 | 해결 방법 |
|---------|-------|-----|
| 상태 확인 결과 `503` | 서비스가 시작되지 않음 | `foundry local start` 또는 클릭 <strong>시작</strong> Foundry Toolkit 사이드바에서 |
| 상태 확인 시간 초과 | 모델이 아직 로드 중임 | 시작 후 30~60초 기다립니다. 대형 모델은 더 오래 걸립니다. |
| `StatusCode: 404` 에서 `/v1/health` | 포트가 잘못됨 | 기본값은 `5273`입니다. 다음을 확인하여 `foundry local status` 실제 포트를 확인합니다. |
| 리소스 부족 | Foundry Local에는 ~4GB의 여유 RAM이 필요합니다 | 다른 애플리케이션을 닫으세요. |
| 모델 다운로드 실패 | 디스크 공간 부족 | 모델 크기는 2~8GB입니다. 공간을 확보한 다음 `foundry model pull <name>` |

### 모델 이름이 일치하지 않음

```powershell
# List downloaded models and their exact aliases
foundry model list
```

다음을 설정합니다. `AZURE_AI_MODEL_DEPLOYMENT_NAME` 에서 `.env` 표시된 정확한 별칭으로 (예: `phi-4-mini`, 다음은 사용하지 마세요. `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` 로컬 실행에서 (경로 B)

실습의 `main.py` 는 다음을 사용합니다. `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local에서는 이 변수가 로컬 서비스를 가리켜야 합니다. 즉, **가 아니라** `AZURE_AI_PROJECT_ENDPOINT`입니다. 다음에 `.env` 이 포함되어 있는지 확인하세요.

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP 도구가 여전히 아웃바운드 호출을 수행함 (경로 B)

이는 예상된 동작입니다. `search_microsoft_learn_for_plan` 도구는 다음에서 학습 리소스를 가져옵니다. `https://learn.microsoft.com/api/mcp`. **스킬 이름 쿼리만** 네트워크를 통해 전송됩니다. 이력서와 JD 텍스트는 사용자 장치에서만 처리되며 외부로 전송되지 않습니다. 완전한 오프라인 작업이 필요한 경우, 엔드포인트에 연결할 수 없을 때 고정된 `try/except` URL을 반환하는 대체 로직을 `learn.microsoft.com` 도구에 추가하세요.

---

## 도움 받기

위 해결 방법을 시도한 뒤에도 문제가 해결되지 않는 경우:

1. **서버 로그를 확인하세요** - 대부분의 오류는 터미널에 Python 스택 추적을 표시합니다. 전체 역추적 정보를 읽어보세요.
2. **오류 메시지를 검색하세요** - 오류 텍스트를 복사해 다음에서 검색하세요. [Microsoft Q&A의 Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **이슈를 등록하세요** - 다음에 이슈를 등록하세요. [워크숍 저장소](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 다음 정보를 포함하세요:
   - 오류 메시지 또는 스크린샷
   - 패키지 버전 (`pip list | Select-String "agent-framework"`)
   - Python 버전 (`python --version`)
   - 문제가 로컬에서 발생했는지, 배포 후 발생했는지 여부

---

### 체크포인트

- [ ] 다음 항목을 확인하고 수정하는 방법을 알고 있습니다. `.env` 구성 문제
- [ ] 패키지 버전이 필수 매트릭스와 일치하는지 확인할 수 있습니다.
- [ ] 배포 실패 시 컨테이너 로그를 확인하는 방법을 알고 있습니다.
- [ ] Azure Portal에서 RBAC 역할을 확인할 수 있습니다.

---

**이전:** [07 - 플레이그라운드에서 확인](07-verify-in-playground.md) · **다음:** [09 - 요약 →](09-summary.md) · **홈:** [실습 02 README](../README.md) · [워크숍 홈](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->