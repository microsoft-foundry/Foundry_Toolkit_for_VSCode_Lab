# 이 세션 진행 방법

이 세션을 진행해 주셔서 감사합니다!

워크숍을 진행하기 전에 다음을 수행하세요:

1. 이 문서와 포함된 모든 리소스를 처음부터 끝까지 읽으세요.
2. 세션 진행 녹화본과 워크숍 전체 진행 안내를 시청하세요.
3. 두 가지 실습을 자신의 컴퓨터에서 처음부터 끝까지 직접 진행해 보세요 **최소 한 번** 행사 전에
4. Microsoft Foundry 프로젝트, 모델 배포 및 할당량을 확인하세요.
5. 불분명한 내용이 있으면 유지 관리자에게 문의하세요.

---

## 파일 요약

| 리소스                      | 링크                                                                             | 설명                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 워크숍 슬라이드 자료           | [워크숍 슬라이드 자료](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 발표자 노트와 삽입된 데모 동영상이 포함된 워크숍 발표 슬라이드        |
| 세션 진행 녹화본    | _유지 관리자가 제공 예정_                                               | 워크숍 소개 및 슬라이드 설명 녹화본                                              |
| 워크숍 전체 진행 녹화본 | _유지 관리자가 제공 예정_                                               | 학습자 관점에서 두 실습을 처음부터 끝까지 진행한 녹화본                              |
| 워크숍 문서        | [리포지토리](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | 소스 리포지토리, 실습 README 및 단계별 모듈                                       |
| 실습 01 - 단일 에이전트         | [실습 01](../workshop/lab01-single-agent/README.md)                               | 실습: 다음을 빌드, 테스트 및 배포 *임원에게 설명하듯 쉽게 설명하기* 호스팅 에이전트     |
| 실습 02 - 다중 에이전트 워크플로 | [실습 02](../workshop/lab02-multi-agent/README.md)                                | 4개 에이전트로 구성된 다음을 빌드하는 실습 *이력서-직무 적합도 평가기* 워크플로                     |
| 데모 1: 임원용 에이전트             | [Lab01 에이전트](../../../workshop/lab01-single-agent/agent)                                              | 실습 01 데모: 기술 용어를 임원용 요약으로 바꾸기                          |
| 데모 2: 이력서-직무 적합도 평가기 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 실습 02 데모: 이력서와 직무의 적합도를 평가하고 추천을 생성하는 4개 에이전트 워크플로     |

> **강사를 위한 참고 사항:** 녹화본이 게시되면 슬라이드 자료와 동영상 링크를 추가할 예정입니다. 그때까지는 유지 관리자에게 문의하세요 (참조: [연락처](#contacts)) 최신 자료를 확인하세요.

---

## 시작하기

이 워크숍에서는 개발자가 AI 에이전트를 빌드, 테스트 및 배포하는 방법을 배웁니다. 대상은 **Microsoft Foundry Agent Service** 의 **호스팅 에이전트** 이며, 모든 작업은 VS Code에서 **Microsoft Foundry Toolkit** 확장을 사용해 수행합니다.

워크숍은 슬라이드, **실시간 데모 2개**, 및 **실습 2개**.

### 진행 시간

#### 전체 진행 (약 2시간)

| 시간            | 설명                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 소개: 호스팅 에이전트, Foundry Agent Service 및 툴킷         |
| 10:00 - 20:00   | 데모: 임원용 에이전트 전체 진행                                     |
| 20:00 - 60:00   | 실습 01 - 단일 에이전트 (빌드, 로컬 테스트, 배포, 플레이그라운드)     |
| 60:00 - 110:00  | 실습 02 - 다중 에이전트 워크플로 (이력서-직무 적합도 평가기)         |
| 110:00 - 120:00 | 마무리, 질의응답 및 지속 학습 리소스                       |

#### 단축 진행 (약 75분)

| 시간          | 설명                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 소개 및 개요                                           |
| 10:00 - 20:00 | 데모: 임원용 에이전트                                        |
| 20:00 - 70:00 | 실습 01만 진행 (참석자에게 실습 02를 자기 주도 학습으로 안내)        |
| 70:00 - 75:00 | 마무리 및 질의응답                                              |

### 준비

| 리소스                       | 링크                                                                                          | 설명                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| 워크숍 문서         | [리포지토리](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | 워크숍 문서 및 소스                 |
| 실습 01 안내            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | 단일 호스팅 에이전트 실습                 |
| 실습 02 안내            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | 다중 에이전트 워크플로 실습                |
| 필수 구성 요소 체크리스트        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 필요한 도구, 계정 및 Azure 액세스        |
| 호스팅 에이전트 빠른 시작 (azd) | [학습](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | 호스팅 에이전트를 배포하는 공식 빠른 시작 `azd` |
| 호스팅 에이전트 지원 지역 | [학습](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | 호스팅 에이전트가 지원되는 지역 (미리 보기)     |

### 강사 필수 구성 요소

진행 전에 다음을 준비하세요:

- 리소스를 만들 수 있는 권한이 있는 **Azure 구독** 이 필요합니다 (리소스 그룹에 대한 소유자 또는 기여자 권한).
- 다음에 대한 액세스 권한 **Microsoft Foundry 프로젝트** 가 필요합니다. 프로젝트는 [호스팅 에이전트를 지원하는 지역](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Foundry 프로젝트에 **gpt-4.1** (또는 **gpt-4.1-mini**) 에 대한 할당량이 필요합니다.
- 다음 도구가 설치되어 있어야 합니다:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 확장](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (선택 사항)
  - Python 3.12 이상

진행 전에 [호스팅 에이전트 빠른 시작을 `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 최소 한 번 실행해 보세요. 그러면 학습자가 막혔을 때 참조할 수 있는 정상 작동이 확인된 Foundry 프로젝트, 모델 배포 및 Azure Container Registry를 준비할 수 있습니다.

---

## 슬라이드 설명

자료는 실습과 동일한 흐름으로 진행됩니다. 각 섹션에서 다음 내용을 설명하는 것이 좋습니다:

| 섹션                     | 핵심 메시지                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| 제목 및 안건            | 이번 워크숍은 *VS Code에서 Foundry로 이어지는 과정이며* 포털을 오갈 필요가 없다는 점을 강조하세요.                                |
| 왜 호스팅 에이전트인가요?          | 관리형 런타임, ACR 기반 배포, OpenAI 호환 `/responses` API, Foundry 프로젝트 범위로 제한됩니다.        |
| 아키텍처 다이어그램        | 다음의 흐름을 설명하세요: [README 아키텍처](../README.md#architecture): 스캐폴드, Inspector, ACR, Agent Service.   |
| 호스팅 에이전트의 구성   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - 각 파일의 역할                              |
| 실시간 데모: 임원용 에이전트  | VS Code로 전환하고 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) 데모를 처음부터 끝까지 실행하세요 (참조: [데모 1](#demo-1-executive-agent)). |
| 실시간 데모: 이력서-직무 적합도 평가기 | VS Code로 전환하고 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4개 에이전트 데모를 실행하세요 (참조: [데모 2](#demo-2-resume-to-job-fit-evaluator)). |
| 실습 01 안내                | 학습자에게 진행을 넘기세요. 다음을 안내하세요: [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| 다중 에이전트 패턴        | 순차 실행, 동시 실행, 핸드오프를 소개한 뒤 실습 02를 시작하세요.                                           |
| 실습 02 안내                | 학습자에게 진행을 넘기세요. 다음을 안내하세요: [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| 마무리 및 리소스       | 다음의 지속 학습 링크 [추가 리소스](#additional-resources) 섹션에서 확인할 수 있습니다.                      |

---

## 데모

진행 중 실시간 데모 두 가지를 포함합니다. 각 데모에 10분을 배정하세요.

| 데모 | 실습 | 파일 | 보여 줄 내용 |
|------|-----|-------|--------------|
| 임원용 에이전트 | 실습 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | 단일 호스팅 에이전트: 기술 용어를 임원용 요약으로 바꾸기 |
| 이력서-직무 적합도 평가기 | 실습 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4개 에이전트 오케스트레이션: 이력서와 직무의 적합도를 평가하고 추천 생성 |

### 데모 1: 임원용 에이전트

독립 실행형 에이전트입니다. 위치: [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). 실습 01 전에 10분 데모로 활용하세요.

1. 열고 [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) 에이전트 정의를 살펴보세요 (시스템 프롬프트, 모델, 프레임워크).
2. `F5`를 눌러 로컬에서 **Agent Inspector**를 실행합니다.
3. 샘플 프롬프트를 붙여 넣으세요. 위치: [README](../README.md#see-it-in-action) 임원용 요약 응답을 보여 주세요.
4. 다음을 보여 주세요: [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) 및 [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) 을 통해 배포 아티팩트를 설명하세요.
5. 배포 흐름을 시연하세요 (Docker 빌드, ACR 푸시, 호스팅 에이전트 생성) 완료될 때까지 기다리지 않아도 됩니다.

### 데모 2: 이력서-직무 적합도 평가기

4개 에이전트 워크플로입니다. 위치: [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). 실습 02 전에 10분 데모로 활용하세요.

1. 열고 [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 순차 오케스트레이션에서 네 에이전트가 연결되는 방식을 보여 주세요.
2. `F5`를 눌러 다중 에이전트 워크플로의 **Agent Inspector**를 실행합니다.
3. Inspector 채팅에 짧은 직무 설명과 샘플 이력서를 붙여 넣으세요.
4. 이력서 분석기, 직무 요건 추출기, 적합도 평가기, 추천 작성기로 이루어진 4개 에이전트 파이프라인을 설명하세요.
5. 각 하위 에이전트의 출력이 다음 에이전트의 컨텍스트가 되는 방식을 짚으면서 핸드오프 패턴을 강조하세요.
6. 다음을 보여 주세요: [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) 데모 1의 단일 에이전트 방식과 비교하세요.

---

## 진행 팁

- **초반에 기대치를 설정하세요.** 호스팅 에이전트는 미리 보기 단계입니다. 실습 중 예상치 못한 문제가 생기지 않도록 지역 제한과 할당량을 미리 알려 주세요.
- **먼저 필수 구성 요소 확인 작업을 실행하세요.** 두 실습에는 모두 `Validate prerequisites` VS Code 작업이 포함되어 있습니다. 코드 작성 전에 참석자가 이 작업을 실행하게 하세요.
- **Agent Inspector를 계속 표시해 두세요.** 학습자가 로컬에서 요청이 `/responses` 왕복하는 과정을 볼 때 대부분의 "아하!" 순간이 찾아옵니다.
- **백업 프로젝트를 준비하세요.** 학습자의 Foundry 프로젝트에서 할당량 문제가 발생하면 전체 진행이 중단되지 않도록 배포 단계에 사용할 사전 프로비저닝된 프로젝트를 제공하세요.
- **참석자끼리 짝을 지어 주세요.** 실습 02의 (다중 에이전트) 실습은 파트너와 오케스트레이션을 함께 논의하면 훨씬 수월합니다.
- **문서 모듈을 확인 지점으로 활용하세요.** 각 실습의 `docs/` 폴더는 번호가 매겨진 모듈로 나뉘어 있으므로 자연스러운 중단 지점으로 활용하세요.
- **기본 Docker 이미지를 미리 가져오세요** 공용 실습 컴퓨터에서 레지스트리 속도 제한을 피할 수 있습니다.

---

## 진행 중 문제 해결

| 증상                                      | 먼저 시도할 방법                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector가 연결되지 않음               | 포트가 `8088` 사용 가능한지, 그리고 `Run Agent HTTP Server` 작업이 실행 중인지 확인하세요.               |
| 디버거가 연결되지 않음                     | 포트가 `5679` 사용 가능한지 확인하세요. 이미 `debugpy` 사용 중이라면 VS Code를 다시 시작하세요.                           |
| `azd up` 인증 오류와 함께 실패               | 다음을 실행하고 `az login` 및 `azd auth login`올바른 테넌트가 선택되었는지 확인하세요.                              |
| ACR 푸시 단계에서 배포가 멈춤                 | Docker Desktop이 실행 중인지, 사용자에게 레지스트리의 `AcrPush` 권한이 있는지 확인하세요.                              |
| 모델에서 404를 반환함 / 배포를 찾을 수 없음     | 에 지정된 모델 배포 이름이 `agent.yaml` Foundry 프로젝트의 배포 이름과 일치해야 합니다.              |
| 호스팅 에이전트가 다음 상태에서 멈춤: `Provisioning`         | 프로젝트 지역이 호스팅 에이전트를 [지원하는지](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 와 할당량을 사용할 수 있는지 확인하세요. |
| 플레이그라운드에서 401을 반환함                       | VS Code 활동 표시줄에서 Foundry 확장에 다시 인증하세요.                                     |

더 자세한 안내는 각 실습에 포함된 자체 `08-troubleshooting.md` 문서를 참조하도록 학습자에게 안내하세요:

- 실습 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 실습 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## 이 세션 사용자 지정

청중에 맞게 워크숍을 조정해도 좋습니다. 일반적인 변경 방법은 다음과 같습니다:

- **백엔드 개발자 대상:** 다음 내용을 더 자세히 다루세요: `agent.yaml`, Docker 및 ACR. 플레이그라운드 데모는 줄이세요.
- **시민 개발자 대상:** 스캐폴딩은 Foundry 확장 UI에서 진행하고 CLI 단계는 줄이세요.
- **60분 단일 세션:** 소개, 데모 및 실습 01만 진행하세요.
- **워크숍 전용 (슬라이드 없음) 형식:** 두 실습 README를 모두 열고 기본 진행 대본으로 사용하세요.

실습을 확장하는 경우, 다른 트레이너들도 활용할 수 있도록 PR을 통해 변경 사항을 기여해 주세요.

---

## 추가 리소스

- [Microsoft Foundry 문서](https://learn.microsoft.com/azure/ai-foundry/)
- [호스팅 에이전트 개요](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [빠른 시작: 첫 번째 호스팅 에이전트 배포 (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [호스팅 에이전트 배포 (방법)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 연락처

이 세션을 진행하면서 질문이 있으면 [워크숍 저장소](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 에 이슈를 열고 유지관리자를 태그하세요.

| 역할                | 이름           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| 유지관리자 / 연락처| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->