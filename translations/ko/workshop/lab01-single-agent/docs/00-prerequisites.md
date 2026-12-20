# 모듈 0 - 소개

⏱️ ~10분

> [!WARNING]
> **미리 보기 및 제한 사항:** [호스팅 에이전트](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 현재 **공개 미리 보기** 상태이며 프로덕션 워크로드에는 권장하지 않습니다. 다음 사항에 유의하세요:
> - **지원 지역이 제한되어 있습니다** 확인하세요 [지역 제공 여부](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 리소스를 만들기 전에 확인하세요. 지원되지 않는 지역을 선택하면 배포가 실패합니다.
> - 해당 `agent-framework-foundry-hosting` 패키지는 사전 릴리스 버전이며 API는 버전 간에 변경될 수 있습니다.
> - 규모 제한: 호스팅 에이전트는 복제본을 0~5개 지원합니다 (0개로 축소하는 경우 포함).
> - 이 워크숍에 소개된 일부 기능은 서비스가 정식 출시를 향해 나아가는 동안 변경될 수 있습니다.

## 만들 내용

이 워크숍에서는 **"임원에게 설명하듯 쉽게"** 에이전트를 만들게 됩니다. 이 호스팅 AI 에이전트는 복잡한 기술 업데이트를 평이한 영어로 된 임원용 요약으로 다시 작성합니다.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**이 에이전트는 다음을 사용합니다:**
- **Microsoft Agent Framework** - 에이전트 로직 및 구조 구현
- **VS Code용 Foundry Toolkit** - 스캐폴딩, 로컬 테스트 및 배포
- **AI 모델** (예: `gpt-4.1-mini/gpt-5-mini`) - 요약 생성

이 실습을 마치면 Agent Inspector를 통해 로컬에서 테스트할 수 있는 에이전트가 완성됩니다. 원한다면 클라우드에 배포할 수도 있습니다.

---

## 호스팅 에이전트란?

호스팅 에이전트는 **호스팅 에이전트** Microsoft Foundry에서 관리형 서비스로 실행되는 AI 에이전트입니다. 직접 인프라를 관리하는 대신 에이전트 코드를 컨테이너로 패키징하면 Foundry가 표준 HTTP 엔드포인트를 통해 확장, 호스팅 및 노출을 처리합니다.

| 개념 | 의미 |
|---------|--------------|
| <strong>에이전트</strong> | 사용자 메시지를 받고 AI 모델을 호출한 뒤 구조화된 응답을 반환하는 Python 코드 |
| <strong>호스팅</strong> | Foundry가 컨테이너를 실행하므로 VM, Kubernetes 또는 관리해야 할 인프라가 필요하지 않습니다 |
| **응답 프로토콜** | 표준 HTTP API (`POST /responses`) 모든 클라이언트가 에이전트와 상호 작용하기 위해 호출할 수 있습니다 |
| **Agent Inspector** | 로컬 테스트 UI (Foundry Toolkit에 기본 제공) 배포하기 전에 에이전트와 대화할 수 있습니다 |

이 워크숍에서는 처음부터 완전히 호스팅된 에이전트까지 만들어 봅니다. 원한다면 로컬 테스트까지만 진행해도 됩니다.

---

## 진행 경로 선택

> ⚠️ **계속하기 전에 경로 하나를 선택하세요.** 선택한 경로에 따라 설치할 도구와 적용할 모듈이 달라집니다. 구독을 받게 되면 나중에 경로 B에서 경로 A로 전환할 수 있습니다.

<details open>
<summary><strong>🅰️ 경로 A - Azure 클라우드 (Azure 구독 필요)</strong></summary>

| | 세부 정보 |
|---|---|
| **대상?** | 활성 Azure 구독이 있고 Foundry 리소스를 만들 수 있는 사용자 |
| <strong>모델</strong> | Foundry를 통한 Azure OpenAI (예: `gpt-4.1-mini/gpt-5-mini`) |
| **포함 모듈** | 모든 모듈 (00–07) |
| **클라우드에 배포?** | ✅ 예 - 처음부터 끝까지 전체 배포 |

</details>

<details open>
<summary><strong>🅱️ 경로 B - 로컬 / 무료 티어 (Azure 구독 불필요)</strong></summary>

| | 세부 정보 |
|---|---|
| **대상?** | MVP, 학생 또는 Azure에 액세스할 수 없는 모든 사용자 |
| <strong>모델</strong> | **Foundry Local** (무료이며 컴퓨터에서 실행됩니다) |
| **포함 모듈** | 모듈 00~04 (배포 및 클라우드 확인 건너뛰기) |
| **클라우드에 배포?** | ❌ 아니요 - Agent Inspector를 통한 로컬 테스트만 가능 |

</details>

---

## 모든 경로: 필수 도구

아래 도구를 각각 설치하세요. 설치한 후 확인 명령을 실행하여 정상 작동하는지 확인하세요.

| # | 도구 | 버전 | 설치 | 확인 (예상 출력) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | 최신 버전 | [code.visualstudio.com](https://code.visualstudio.com/) | 오류 없이 열림 |
| 2 | **Python** | 3.12 이상| [python.org/다운로드](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **VS Code용 Foundry Toolkit** | 최신 버전 | 확장 ID: `ms-windows-ai-studio.windows-ai-studio` | 활동 표시줄에 Foundry 아이콘 표시 |
| 4 | **VS Code용 Python 확장** | 최신 버전 | 확장 ID: `ms-python.python` | 확장 패널에 설치됨 |

> [!TIP]
> **설치 유용 팁:**
> - **Python PATH (Windows):** 반드시 확인하세요 **"Add Python to PATH"** Python 설치 프로그램의 첫 화면에서 이 옵션을 선택하세요. 선택하지 않으면 `python` 터미널에서 인식되지 않습니다.
> - **여러 Python 버전:** Python 3.10과 3.12가 모두 설치되어 있다면 다음을 사용하세요 `python3.12 -m venv .venv` 가상 환경에 올바른 버전이 사용되도록 합니다.
> - **Docker WSL 2 (Windows):** Docker Desktop을 설치할 때 다음 항목이 선택되어 있는지 확인하세요 **WSL 2 백엔드** Hyper-V를 사용하는 Docker는 더 느리며 Foundry 컨테이너 빌드에서 문제를 일으킬 수 있습니다.
> - **Docker가 시작되지 않는 경우?** Docker Desktop을 실행한 후 30~60초 기다리세요. 다음을 실행하세요 `docker info` - "Cannot connect to the Docker daemon"이 표시되면 Docker가 아직 초기화 중입니다.
> - **VS Code 확장이 로드되지 않는 경우?** 확장을 설치한 후 창을 다시 로드하세요: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows 사용자:** 확인하세요 **"Add Python to PATH"** Python 설치 중에 이 옵션을 선택하세요.



**다음:** [01 - 설정 →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->