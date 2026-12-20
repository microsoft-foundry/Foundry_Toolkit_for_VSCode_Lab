# 모듈 9 - 요약 및 다음 단계

⏱️ ~5분

**축하합니다!** 구축하고 테스트했으며 (Path A를 선택했다면) Microsoft Foundry와 VS Code용 Foundry Toolkit을 사용해 다중 에이전트 워크플로를 배포했습니다.

---

## 구축한 내용

다중 에이전트 호스팅 워크플로인 **이력서 → 채용 공고 적합도 평가기** 는 다음과 같은 기능을 제공합니다.
- HTTP를 통해 이력서와 채용 공고를 수신합니다 (`POST /responses`)
- 4개의 전문 에이전트를 순차 파이프라인으로 실행합니다. 각 에이전트는 다음 에이전트에 필요한 데이터를 전달합니다
- 적합도 점수를 반환합니다 (0~100점과 세부 항목)을 제공하고, 기술 및 자격증 격차 목록과 각 격차에 관한 실제 Microsoft Learn 링크가 포함된 맞춤형 학습 로드맵도 반환합니다
- Microsoft Learn MCP 서버를 호출합니다 (`https://learn.microsoft.com/api/mcp`) 각 기술 격차에 대한 공식 학습 자료를 가져옵니다
- Microsoft Foundry Agent Service에서 단일 컨테이너형 호스팅 에이전트로 실행됩니다

---

## 학습한 주요 개념

| 개념 | 실습한 내용 |
|---------|-------------------|
| **다중 에이전트 오케스트레이션** | `WorkflowBuilder` 을 사용한 순차 파이프라인 `add_edge()` |
| **에이전트 전문화** | 초점을 좁힌 에이전트 4개가 범용 에이전트 하나보다 더 뛰어난 성능을 냅니다 |
| **콘텐츠 라우터 패턴** | ResumeParser는 라우터 역할도 하며, JD 텍스트를 다음 항목에 보존합니다: `[JOB DESCRIPTION PASS-THROUGH]` 섹션에 보존하여 후속 에이전트가 액세스할 수 있게 합니다 (가 필요한 이유는 `context_mode="last_agent"` 은 오직 `start_executor` 만 원시 사용자 메시지를 보기 때문입니다) |
| **콘텐츠 릴레이 패턴** | JD Agent가 JD를 릴레이합니다 `[PARSED RESUME PASS-THROUGH]` 를 전달하여 MatchingAgent가 두 프로필을 모두 받게 합니다. 팬인 그래프에서 발생하는 OR 의미 체계의 이중 트리거를 방지합니다 |
| **MCP 도구 통합** | `@tool` + `streamable_http_client` 외부 MCP 서버 호출 |
| **호스팅 에이전트 수명 주기** | 스캐폴드 생성 → 구성 → 로컬 테스트 → 배포 → 클라우드에서 확인 |
| **`context_mode="last_agent"`** | 각 실행기는 바로 앞선 실행기의 출력만 확인합니다 |
| **Foundry Toolkit 워크플로** | 스캐폴드 마법사, Agent Inspector, Workflow Visualizer, 원클릭 배포 |

---

## 완료한 내용

<details open>
<summary><strong>🅰️ Path A - Foundry 구독</strong></summary>

- [x] Lab 01 설정 확인: 프로젝트, 모델, RBAC가 여전히 활성 상태임
- [x] Workflows 템플릿을 사용해 다중 에이전트 프로젝트의 스캐폴드를 생성함
- [x] 에이전트 지침 4개 작성 (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Microsoft Learn MCP 도구를 다음과 통합함 `streamable_http_client`
- [x] 다음으로 워크플로 그래프를 연결함 `WorkflowBuilder` (콘텐츠 릴레이를 포함한 순차 파이프라인)
- [x] 스모크 테스트 2개로 로컬 테스트함 (Agent Inspector) - 적합도 점수, 격차 카드, MCP URL
- [x] Foundry Agent Service에 배포함 (컨테이너화, 관리 ID)
- [x] 클라우드 플레이그라운드에서 확인함 - 로컬 결과와 구조적으로 일치

</details>

<details open>
<summary><strong>🅱️ Path B - Foundry Local</strong></summary>

- [x] Lab 01 설정 확인: Foundry Local이 로컬 모델과 함께 실행 중임
- [x] Workflows 템플릿을 사용해 다중 에이전트 프로젝트의 스캐폴드를 생성함
- [x] 에이전트 지침 4개를 작성하고 워크플로 그래프를 연결함
- [x] Microsoft Learn MCP 도구를 통합함
- [x] 스모크 테스트 2개로 로컬 테스트함
- [x] 클라우드 리소스 없이 다중 에이전트 동작을 검증함

</details>

---

## 다음 단계

### 계속 학습하기

| 리소스 | 설명 |
|----------|-------------|
| **[Agent Framework SDK 참조](https://learn.microsoft.com/agent-framework/)** | 다음의 API 문서 `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP 도구 카탈로그](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | 에이전트를 다른 MCP 서버에 연결합니다 (Bing, GitHub, 사용자 지정 서버) |
| **[지식 추가 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 문서, 벡터 저장소 또는 Bing 검색을 사용해 에이전트의 응답에 근거를 제공합니다 |
| **[Foundry 평가](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | 자동 평가기로 대규모 에이전트 품질을 측정합니다 |
| **[Microsoft Foundry 설명서](https://learn.microsoft.com/azure/foundry/)** | 전체 플랫폼 참조 |
| **[Foundry Toolkit - 새로운 기능](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 확장 프로그램 릴리스 정보 및 변경 로그 |

### 이 워크플로를 확장하는 아이디어

- **다섯 번째 에이전트 추가** - 격차 보고서를 바탕으로 예상 면접 질문을 만드는 면접 코치
- **Bing 그라운딩 도구 추가** - JD Agent가 비슷한 채용 공고를 검색하여 요구 사항을 보강하도록 합니다
- **이력서 데이터베이스에 연결** - 사용자 지정 도구를 통해 데이터베이스에서 후보자 프로필을 가져옵니다 `@tool`
- **다른 모델 사용** - 다음을 비교합니다 `gpt-4.1` 와 `gpt-4.1-mini` 출력 품질 및 지연 시간
- **Foundry로 평가** - Evaluations 기능을 사용해 적합도 보고서를 기준 데이터 세트와 비교 평가합니다

### Path B 사용자: 클라우드 배포로 업그레이드

클라우드에 배포할 준비가 되면 다음을 수행하세요.
1. Azure 구독 만들기 ([azure.microsoft.com/무료](https://azure.microsoft.com/free/))
2. 완료 [Lab 01, Module 01](../../lab01-single-agent/docs/01-setup.md) (프로젝트 만들기, 모델 배포, RBAC 할당)
3. 다음을 업데이트합니다 `.env` Foundry 프로젝트 엔드포인트와 모델 배포 이름을 사용합니다
4. 다음 단계부터 계속합니다 [모듈 06 - Foundry에 배포](06-deploy-to-foundry.md)

---

## 리소스 정리 (선택 사항)

이 워크숍에서 만든 Azure 리소스를 제거하려면 다음을 수행하세요.

### 옵션 1: 리소스 그룹 삭제 (모든 항목이 제거됩니다)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 옵션 2: 호스팅 에이전트만 삭제

1. 다음을 엽니다 [ai.azure.com](https://ai.azure.com) → 프로젝트 → <strong>빌드</strong> → <strong>에이전트</strong>.
2. 다음을 찾습니다 **PersonalCareerCopilot** → 클릭 <strong>삭제</strong>.

### 옵션 3: 모델 배포 삭제

1. Foundry 사이드바에서 프로젝트를 펼친 다음 → <strong>모델</strong>.
2. 모델 배포를 마우스 오른쪽 버튼으로 클릭한 다음 → <strong>삭제</strong>.

> **비용 참고:** 호스팅 에이전트는 실행 중일 때만 비용이 발생합니다. 에이전트를 중지하거나 삭제하면 지속적으로 부과되는 요금은 없습니다. 모델 배포에는 예약된 용량에 대해 소액의 요금이 발생할 수 있으므로, 사용을 마쳤다면 삭제하세요.

---

**이전:** [08 - 문제 해결](08-troubleshooting.md) · **홈:** [Lab 02 README](../README.md) · [워크숍 홈](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->