# 모듈 7 - Playground에서 확인

⏱️ ~10분

이 모듈에서는 VS Code와 Foundry Portal에서 배포된 다중 에이전트 워크플로를 테스트하여 에이전트가 로컬 테스트와 동일하게 동작하는지 확인합니다.

---

## 배포 후 다시 테스트하는 이유

호스팅 환경은 몇 가지 중요한 점에서 로컬 환경과 다릅니다.

| | 로컬 | 호스팅 |
|--|-------|--------|
| **ID** | 개인 계정으로 로그인 (`DefaultAzureCredential`) | 에이전트별 전용 Entra ID (배포 시 자동으로 프로비저닝됨) |
| <strong>엔드포인트</strong> | `http://localhost:8088/responses` | Foundry Agent Service 관리 URL |
| <strong>네트워크</strong> | 사용자 컴퓨터 → Azure OpenAI + MCP | Azure 백본 (지연 시간 감소) |

잘못 구성된 환경 변수, RBAC 문제 또는 차단된 MCP 아웃바운드 호출이 있으면 여기에서 가장 먼저 확인할 수 있습니다.

---

## 옵션 A: VS Code Playground에서 테스트 (먼저 권장)

### 1단계: 호스팅된 에이전트로 이동

1. 클릭하여 **Foundry Toolkit** 활동 표시줄의 아이콘을 엽니다.
2. 아래에서 **내 리소스**, 를 클릭한 다음 <strong>에이전트</strong> 프로젝트 아래에서 선택하고 **호스팅된 에이전트** 탭을 클릭한 다음 에이전트를 클릭합니다.

![Details 탭이 열린 호스팅된 에이전트 Playground. Deployment Details에 에이전트 상태가 Running으로 표시됨](../../../../../translated_images/ko/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2단계: 상태 확인

1. 호스팅된 에이전트 Playground가 <strong>열리고</strong> Details **탭이 표시됩니다.** 탭에서
2. 확인합니다. **Deployment Details의** → <strong>상태가</strong> 활성 <strong>인지</strong> (VS Code에는 "Running" 또는 "Started"가 표시될 수 있습니다. 둘 다 준비가 완료된 동일한 상태를 의미합니다.).

### 3단계: Playground 열기

1. 클릭하여 **Playground** 탭을 엽니다.
2. VS Code 탭에 채팅 창이 열립니다.

### 4단계: 스모크 테스트 실행

아래 세 가지 스모크 테스트를 실행합니다. 테스트 1에서는 다음의 프롬프트를 재사용합니다. [모듈 5](05-test-locally.md)각 메시지를 Playground 입력란에 입력하고 <strong>보내기</strong> (또는 **Enter**).

#### 테스트 1 - 전체 이력서 + JD (표준 흐름)

모듈 5, 테스트 1의 전체 이력서 + JD 프롬프트를 붙여 넣습니다. (Jane Doe + Contoso Ltd의 Senior Cloud Engineer).

**예상 결과:**
- 계산 내역이 포함된 적합도 점수 (100점 만점 기준)
- 일치하는 기술 섹션
- 부족한 기술 섹션
- **누락된 기술마다 하나의 격차 카드** Microsoft Learn URL 포함
- 기간이 표시된 학습 로드맵

#### 테스트 2 - 간단한 짧은 테스트 (최소한의 입력)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**예상 결과:**
- 더 낮은 적합도 점수 (< 40)
- 단계별 학습 경로를 포함한 솔직한 평가
- 여러 개의 격차 카드 (AWS, Kubernetes, Terraform, CI/CD, 경험 격차)

#### 테스트 3 - 적합도가 높은 후보자

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**예상 결과:**
- 높은 적합도 점수 (≥ 80)
- 면접 준비와 역량 다듬기에 중점
- 격차 카드가 거의 없거나 없음
- 준비에 중점을 둔 짧은 일정

### 5단계: 로컬 결과와 비교

로컬 응답을 저장해 둔 모듈 5의 메모나 브라우저 탭을 엽니다. 각 테스트마다 다음을 확인합니다.

- 응답의 **구조가 동일한가** (적합도 점수, 격차 카드, 로드맵)?
- 응답이 **동일한 점수 산정 기준을 따르는가** (100점 만점 계산 내역)?
- 격차 카드에 **Microsoft Learn URL이** 계속 포함되어 있는가?
- 누락된 기술마다 **격차 카드가 하나씩 있는가** (잘리지 않았는가?)?

> **표현에 약간의 차이가 있는 것은 정상입니다.** - 모델은 비결정적입니다. 구조, 점수의 일관성, MCP 도구 사용에 중점을 두세요.

---

## 옵션 B: Foundry Portal에서 테스트

Foundry Portal은 [웹 기반 Playground를](https://ai.azure.com) 제공하므로 팀원이나 이해관계자와 공유할 때 유용합니다.

### 1단계: Foundry Portal 열기

1. 브라우저를 열고 다음으로 이동합니다. [https://ai.azure.com](https://ai.azure.com).
2. 워크숍 내내 사용한 Azure 계정으로 로그인합니다.

### 2단계: 프로젝트로 이동

1. 홈 페이지 왼쪽 사이드바에서 **최근 프로젝트** 를 찾습니다.
2. 프로젝트 이름을 클릭합니다. (예: `workshop-agents`).
3. 프로젝트가 보이지 않으면 **모든 프로젝트** 를 클릭하고 검색합니다.

### 3단계: 배포된 에이전트 찾기

1. 프로젝트 왼쪽 탐색에서 <strong>빌드</strong> → <strong>에이전트</strong> (를 클릭하거나 <strong>에이전트</strong> 섹션을 찾습니다.).
2. 에이전트 목록이 표시됩니다. 배포된 에이전트를 찾습니다. (예: `PersonalCareerCopilot`).
3. 에이전트 이름을 클릭하여 세부 정보 페이지를 엽니다.

### 4단계: Playground 열기

1. 에이전트 페이지가 **Playground** 탭에서 열립니다. 다른 탭이 선택되어 있다면 **Playground**.
2. 탭을 클릭합니다. 오른쪽 위의 <strong>버전</strong> 선택기에 방금 배포한 버전이 표시되는지 확인합니다.
3. 채팅 인터페이스가 열립니다.

### 5단계: 동일한 스모크 테스트 실행

위의 VS Code Playground 섹션에서 테스트 3개를 모두 반복합니다. 각 응답을 로컬 결과인 (모듈 5) 및 VS Code Playground 결과와 비교합니다. (위 옵션 A).

---

## 다중 에이전트 관련 검증

기본적인 정확성 외에도 다음 다중 에이전트 전용 동작을 확인합니다.

### MCP 도구 실행

| 확인 항목 | 검증 방법 | 통과 조건 |
|-------|---------------|----------------|
| MCP 호출 성공 | 격차 카드에 `learn.microsoft.com` URL 포함 | 대체 안내가 아닌 실제 URL |
| 여러 MCP 호출 | 각 High/및 Medium 우선순위 격차에 리소스가 있음 | 첫 번째 격차 카드만이 아님 |
| MCP 대체 동작 | URL이 없으면 대체 텍스트가 표시되는지 확인 | 에이전트가 여전히 격차 카드를 생성함 (URL 유무와 관계없이) |

### 에이전트 조정

| 확인 항목 | 검증 방법 | 통과 조건 |
|-------|---------------|----------------|
| 에이전트 4개 모두 실행됨 | 출력에 적합도 점수와 격차 카드가 모두 포함됨 | 점수는 MatchingAgent에서, 카드는 GapAnalyzer에서 가져옴 |
| 순차 실행 | 응답 시간이 적절함 (< 2분) | 시간이 > 3분을 넘으면 터미널 로그에서 오류를 확인합니다. |
| 데이터 흐름 무결성 | 격차 카드가 매칭 보고서에 있는 기술을 참조함 | JD에 없는 기술을 환각으로 만들어내지 않음 |

---

## 검증 기준

이 기준을 사용하여 호스팅 환경에서 다중 에이전트 워크플로가 동작하는지 평가합니다.

| # | 평가 기준 | 통과 조건 | 통과 여부 |
|---|----------|---------------|-------|
| 1 | **기능 정확성** | 에이전트가 이력서 + JD에 대해 적합도 점수와 격차 분석을 반환함 | |
| 2 | **점수 일관성** | 적합도 점수가 계산 내역과 함께 100점 만점 기준으로 산출됨 | |
| 3 | **격차 카드 완전성** | 누락된 기술마다 카드 하나씩 생성 (잘리거나 합쳐지지 않음) | |
| 4 | **MCP 도구 통합** | 격차 카드에 실제 Microsoft Learn URL이 포함됨 | |
| 5 | **구조 일관성** | 로컬 실행과 호스팅 실행의 출력 구조가 일치함 | |
| 6 | **응답 시간** | 호스팅된 에이전트가 전체 평가를 2분 이내에 반환함 | |
| 7 | **오류 없음** | HTTP 500 오류, 시간 초과 또는 빈 응답이 없음 | |

> "통과"란 하나 이상의 Playground에서 스모크 테스트 3개 모두에 대해 7개 기준을 모두 충족한다는 의미입니다. (VS Code 또는 Portal).

---

## Playground 문제 해결

| 증상 | 가능한 원인 | 해결 방법 |
|---------|-------------|-----|
| Playground가 로드되지 않음 | 컨테이너가 다음 상태가 아님: `active` 상태 | 다음으로 돌아가 [모듈 6](06-deploy-to-foundry.md)배포 상태를 확인합니다. 상태가 `creating` |
| 에이전트가 빈 응답을 반환함 | 모델 배포 이름이 일치하지 않음 | 다음을 확인합니다. `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 배포된 모델과 일치하는지 |
| 에이전트가 오류 메시지를 반환함 | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 권한 누락 | 다음 역할을 할당합니다. **[Foundry User](https://aka.ms/foundry-ext-project-role)** (이전 이름: Azure AI User) 프로젝트 범위에서 |
| 격차 카드에 Microsoft Learn URL이 없음 | MCP 아웃바운드가 차단되었거나 MCP 서버를 사용할 수 없음 | 컨테이너가 다음에 연결할 수 있는지 확인합니다. `learn.microsoft.com`. 자세한 내용은 [모듈 8](08-troubleshooting.md) |
| 격차 카드가 하나만 있음 (잘림) | GapAnalyzer 지침에 "CRITICAL" 블록이 누락됨 | 다음 내용을 검토합니다. [모듈 3, 2.4단계](03-configure-agents.md) |
| 적합도 점수가 로컬 결과와 크게 다름 | 다른 모델 또는 지침이 배포됨 | 다음을 비교합니다. `agent.yaml` 환경 변수를 로컬 설정과 `.env`비교합니다. 필요한 경우 다시 배포하세요. |
| Portal에 "Agent not found"가 표시됨 | 배포가 아직 전파 중이거나 실패함 | 2분 기다린 후 새로 고칩니다. 그래도 보이지 않으면 다음에서 다시 배포합니다. [모듈 6](06-deploy-to-foundry.md) |

---

### 확인 사항

- [ ] VS Code Playground에서 에이전트를 테스트함 - 스모크 테스트 3개 모두 통과
- [ ] 에이전트를 테스트함: [Foundry Portal](https://ai.azure.com) Playground - 스모크 테스트 3개 모두 통과
- [ ] 응답 구조가 로컬 테스트 결과와 일관됨 (적합도 점수, 격차 카드, 로드맵)
- [ ] 격차 카드에 Microsoft Learn URL이 포함됨 (호스팅 환경에서 MCP 도구가 작동함)
- [ ] 누락된 기술마다 격차 카드 하나씩 생성됨 (잘림 없음)
- [ ] 테스트 중 오류나 시간 초과 없음
- [ ] 검증 기준 평가 완료 (7개 기준 모두 통과)

---

**이전:** [06 - Foundry에 배포](06-deploy-to-foundry.md) · **다음:** [08 - 문제 해결 →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->