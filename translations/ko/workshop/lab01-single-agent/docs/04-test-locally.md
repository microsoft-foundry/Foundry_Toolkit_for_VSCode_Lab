# 모듈 4 - 로컬에서 테스트

⏱️ ~10분

이 모듈에서는 에이전트를 로컬에서 실행하고, 다음을 사용하여 올바르게 작동하는지 검증합니다 **정상 경로 기능 테스트**. Agent Inspector를 사용하거나 (시각적 UI) 또는 직접 HTTP 호출을 통해 에이전트가 구조화되고 정확한 응답을 생성하는지 확인합니다.

### 로컬 테스트 흐름

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 옵션 1: F5를 눌러 Agent Inspector로 디버깅 (권장)

### 디버거 시작

1. 다음 폴더를 **executive-summary-agent/** VS Code에서 직접 엽니다 (`File → Open Folder`).
2. 다음 **실행 및 디버그** 패널을 엽니다 (`Ctrl+Shift+D`).
3. 드롭다운에서 **로컬 에이전트 HTTP 서버 디버그** 를 선택합니다.
4. **F5**를 누르거나 ▶ 디버깅 시작을 클릭합니다.

> ⚠️ **중요: Python 인터프리터를 선택하세요**
> "ModuleNotFoundError"가 발생하거나 디버거가 시작되지 않으면, VS Code가 가상 환경을 사용하도록 설정해야 합니다:
  > 1. 다음을 누릅니다 `Ctrl+Shift+P` $\rightarrow$ 를 입력합니다 **Python: Select Interpreter**.
  > 2. 프로젝트의 다음 위치에 있는 인터프리터를 선택합니다 `.venv` 폴더 (예: `.\.venv\Scripts\python.exe` Windows의 경우).
  > 3. 디버그 세션을 다시 시작합니다.
> 오류가 계속 발생하면 파일을 `tasks.json` 다음과 같이 수동으로 업데이트합니다:
  > 1. 다음으로 이동합니다 `.vscode/tasks.json` 파일
  > 2. 다음 레이블이 지정된 작업으로 이동합니다: `Run Agent HTTP Server`
  > 3. 명령 값을 다음과 같이 업데이트합니다:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### 실행 결과

1. HTTP 서버가 다음에서 시작됩니다 `http://localhost:8088/responses`.
2. Agent Inspector **패널이 자동으로 열립니다. 테스트용 시각적 채팅 인터페이스입니다.** 중단점이 다음에서 활성화됩니다
3. 터미널에서 다음을 확인합니다: `main.py`.

Agent Inspector가 열리지 않는 경우
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **를 누릅니다:** Foundry Toolkit: Open Agent Inspector `Ctrl+Shift+P` → **localhost:8088에 연결된 Agent Inspector에 표시된 Executive Summary 응답**.

![스크린샷에는 이전 확장 버전의 예전 'AI TOOLKIT' 브랜딩이 표시될 수 있습니다](../../../../../translated_images/ko/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *옵션 2: 터미널에서 테스트.*

---

## 대안 (한 터미널에서 에이전트를 시작하고, 다른 터미널에서 요청을 보냅니다:)

시나리오 테스트: 정상 경로 기능 검증

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## 아래 세 가지 시나리오를 모두 실행합니다. 현실적인 입력에 대해 에이전트가 정확하고 구조화된 출력을 생성하는지 검증합니다.

실행 및 디버그 패널에서 Executive Summary 응답과 함께 실행 중인 Agent Inspector를 표시한 VS Code 화면 **시나리오 1: IT 인시던트 - API 지연 급증** 입력

![예상 동작](../../../../../translated_images/ko/04-local-testing.0c9b1b37b14b0b25.webp)

### ✅ "Executive Summary" 구조를 따름

**발생한 일:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**비즈니스 영향:**
- 다음 단계 (✅ 전문 용어를 사용하지 않음 / "thread pool"도, " / orders"도, "v3.2"도 사용하지 않음)
- ✅ 비즈니스 영향을 명확히 설명함 (예: 사용자가 지연을 경험함/✅ 다음 단계 포함)
- 예: 수정 사항을 배포하고 모니터링 중 (시나리오 2: 데이터 파이프라인 - ETL 실패)
- 입력 (예상 동작)

---

### ✅ 데이터 새로 고침 실패를 쉬운 말로 요약함

**✅ APAC 대시보드에 미치는 영향을 언급함:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**✅ 문제 해결을 위한 다음 단계 포함:**
- ✅ "ETL", "schema" 또는 기타 기술 용어를 언급하지 않음
- 시나리오 3: 보안 - 자격 증명 노출
- 입력
- 예상 동작

---

### ✅ 경영진이 이해하기 쉬운 표현으로 자격 증명

**보안 문제를 설명함:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**✅ 잠재적 위험을 짚음:**
- 무단 액세스/✅ 해결 조치를 명시함
- 자격 증명 교체, 감사 (✅ "static analysis", "commit history" 또는 "hardcoded"와 같은 용어를 포함하지 않음)
- 검증 기준 (각 시나리오에서 다음을 확인합니다:)
- 기준

---

## 통과 조건

구조

| # | 응답이 세 가지 항목을 모두 포함한 "Executive Summary" 형식을 사용함 | 쉬운 표현 |
|---|----------|---------------|
| 1 | **경영진이 이해하지 못할 전문 용어가 없음** | 정확성 |
| 2 | **요약이 입력 내용을 반영하며, 꾸며낸 세부 정보가 없음** | 간결성 |
| 3 | **응답이 100단어 미만임** | 다음 단계 |
| 4 | **명확한 조치 또는 완화 방안이 제시됨** | 디버깅 팁 |
| 5 | <strong>문제</strong> | 해결 방법 |

---

## 에이전트가 시작되지 않음

| 다음을 확인하고 | 값을 확인하고 venv가 활성화되어 있는지 검증한 뒤 실행합니다 |
|-------|-----|
| 응답이 비어 있거나 일반적인 내용임 | 다음의 지침을 검토합니다 `.env` - 출력 형식이 지정되어 있는지 확인합니다 `pip install -r requirements.txt` |
| 응답에 전문 용어가 포함됨 | 지침의 "기술 용어 제거" 규칙을 강화합니다 `main.py` Agent Inspector가 열리지 않음 |
| Foundry Toolkit: Open Agent Inspector | 터미널에 모델 오류가 표시됨 |
| 다음을 확인합니다 | `Ctrl+Shift+P` → **와 정확히 일치하는지** |
| 대소문자 구분 | ✅ 체크포인트 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 에이전트가 오류 없이 로컬에서 시작됨 (Agent Inspector가 열리고 채팅 인터페이스가 표시됨) |

---

### F5를 사용하는 경우

- [ ] 시나리오 1
- [ ] IT 인시던트 (- 구조화된 Executive Summary이며 전문 용어가 없음)
- [ ] **시나리오 2** (데이터 파이프라인) - 비즈니스 영향을 포함한 관련 요약
- [ ] **시나리오 3** (보안 경고) - 적절한 위험 커뮤니케이션
- [ ] **모든 응답이 정의된 출력 구조를 따름** (응답 저장) 복사 또는 스크린샷
- [ ] - 모듈 06에서 클라우드 결과와 비교합니다.

> <strong>이전</strong> (03 - 구성 및 코드 작성) 다음

---

**05 - Foundry에 배포 →:** [시나리오 테스트: 정상 경로 기능 검증](03-configure-and-code.md) · **디버깅 팁:** [체크포인트](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->