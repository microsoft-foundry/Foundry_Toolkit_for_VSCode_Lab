# 모듈 4 - 오케스트레이션 패턴

⏱️ ~10분

이 모듈에서는 Resume Job Fit Evaluator에서 사용하는 오케스트레이션 패턴을 살펴보고 워크플로 그래프를 읽고 수정하고 확장하는 방법을 배웁니다. 이러한 패턴을 이해하는 것은 데이터 흐름 문제를 디버깅하고 자신만의 [다중 에이전트 워크플로](https://learn.microsoft.com/agent-framework/workflows/).

---

## 패턴 1: 순차 체인

워크플로의 기본 패턴은 **순차 체인** 입니다. 각 에이전트의 출력이 바로 다음 에이전트의 입력으로 전달됩니다.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

코드에서 각 `add_edge()` 호출은 체인의 한 단계를 만듭니다:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **왜 팬아웃-팬인이 아니라 순차 방식인가/팬인?** `WorkflowBuilder` 은 **OR 의미론** 을 수신 에지에 적용합니다. 즉, 다운스트림 실행기는 <strong>어떤</strong> 선행 작업이 완료되면 즉시 실행됩니다. 만약 `matching_executor` 에 두 개의 입력 에지가 있다면 (둘 다 `resume_executor` 와 `jd_executor`)에서 연결되므로 ResumeParser가 완료될 때 한 번, JD Agent가 완료될 때 또 한 번 실행되어 GapAnalyzer도 두 번 실행되고 출력도 두 번 나타납니다. 순차 파이프라인은 이런 일을 완전히 방지합니다.

## 패턴 2: 콘텐츠 전달

때문에 `context_mode="last_agent"` 는 각 실행기가 바로 이전 실행기의 <strong>출력만</strong>, 보게 됩니다. 따라서 순차 체인의 에이전트는 다운스트림 에이전트에 필요한 데이터를 명시적으로 전달해야 합니다.

이 워크플로에서는 다음과 같습니다:
- **ResumeParser** JD를 그대로 복사해 `[JOB DESCRIPTION PASS-THROUGH]` (에 넣으므로 JD Agent가 찾을 수 있습니다).
- **JD Agent** 를 복사해 `[PARSED RESUME]` 그대로 `[PARSED RESUME PASS-THROUGH]` (에 넣으므로 MatchingAgent가 두 프로필을 비교할 수 있습니다).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

각 전달 섹션은 **있는 그대로** 복사해야 합니다. 요약하거나 바꾸어 표현하면 해당 내용을 사용하는 다운스트림 에이전트가 제대로 작동하지 않습니다.

---

## 전체 그래프

순차 체인과 콘텐츠 전달 패턴을 결합하면 전체 워크플로가 만들어집니다:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector는 에이전트가 로컬에서 실행 중일 때 동일한 그래프 구조를 보여 줍니다. 스크린샷은 [모듈 5 - 로컬에서 테스트하기](05-test-locally.md) 를 참조하세요.

---

## WorkflowBuilder 코드 읽기

워크플로 그래프는 `main()` 함수에서 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)로 만들어집니다. 세 개의 `add_edge()` 호출이 순차 파이프라인을 구성합니다:

| # | 에지 | 효과 |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent가 수신 `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent가 수신 `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer가 적합도 보고서와 격차 목록을 수신 |

---

## 그래프 수정하기

### 새 에이전트 추가하기

다섯 번째 에이전트를 추가하려면 (예를 들어 **InterviewPrepAgent를** GapAnalyzer 뒤에 추가하려면):

1. 다음 항목을 정의합니다: `INTERVIEW_PREP_INSTRUCTIONS` 상수.
2. 다음을 생성합니다: `Agent` + `AgentExecutor` 객체 (기존 네 개와 동일한 패턴으로).
3. 다음을 추가합니다: `.add_edge(gap_executor, interview_exec)` 에서 `WorkflowBuilder`.
4. 다음을 업데이트합니다: `output_executors=[interview_exec]`.

> **중요:** `start_executor` 는 원시 사용자 입력을 받는 유일한 에이전트입니다. 다른 모든 에이전트는 상류 에지의 출력을 받습니다.

---

## 흔히 발생하는 그래프 오류

| 오류 | 증상 | 해결 방법 |
|---------|---------|-----|
| 에지 누락: `output_executors` | 에이전트는 실행되지만 출력이 비어 있음 | 다음에서 `start_executor` 의 모든 에이전트로 이어지는 경로가 있는지 확인합니다 `output_executors` |
| 순환 종속성 | 무한 루프 또는 시간 초과 | 에이전트가 상류 에이전트로 되돌아가는 연결이 없는지 확인합니다 |
| 에이전트가 `output_executors` 에 입력 에지 없이 존재함 | 출력이 비어 있음 | 에지를 하나 이상 추가합니다 `add_edge(source, that_agent)` |
| 여러 개의 `output_executors` 팬인 없이 | 출력에 한 에이전트의 응답만 포함됨 | 출력을 취합하는 단일 출력 에이전트를 사용하거나 여러 출력을 허용합니다 |
| 누락된 `start_executor` | `ValueError` 빌드 시점에 | 항상 `start_executor` 를 지정합니다 `WorkflowBuilder()` |

---

## 그래프 디버깅

### Agent Inspector 사용하기

1. F5 키를 눌러 에이전트를 로컬에서 시작합니다.
2. Agent Inspector를 엽니다 (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector 열기**).
3. 테스트 메시지를 보냅니다.
4. Inspector의 응답 패널에서 **스트리밍 출력** 을 찾습니다. 각 에이전트의 기여 내용을 순서대로 보여 줍니다.


### 로깅 사용하기

다음에 로깅을 추가해 `main.py` 데이터 흐름을 추적합니다:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

서버 로그에는 에이전트 실행 순서와 MCP 도구 호출이 표시됩니다:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### 확인 사항

- [ ] 워크플로의 두 가지 오케스트레이션 패턴인 순차 체인과 콘텐츠 전달을 식별할 수 있습니다
- [ ] 다음을 수행할 때 `context_mode="last_agent"` 에이전트 간 명시적인 데이터 전달이 필요한 이유를 이해합니다
- [ ] 다음을 읽고 `WorkflowBuilder` 코드를 살펴 각 `add_edge()` 호출을 시각적 그래프와 연결할 수 있습니다
- [ ] 파이프라인 끝에 새 에이전트를 추가하는 방법을 알고 있습니다
- [ ] 흔히 발생하는 그래프 오류와 그 증상을 식별할 수 있습니다

---

**이전:** [03 - 에이전트 및 환경 구성](03-configure-agents.md) · **다음:** [05 - 로컬에서 테스트하기 →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->