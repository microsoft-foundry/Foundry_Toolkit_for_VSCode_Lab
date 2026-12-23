# 실습 02 - 멀티 에이전트 워크플로: 이력서 → 직무 적합성 평가기

## 개요

이 실습 랩에서는 **워크플로 우선 멀티 에이전트 앱** 을 VS Code의 Foundry Toolkit을 사용해 구축하고 Microsoft Foundry Agent Service에 배포합니다.

**구축할 내용:** 이력서와 직무 설명을 분석하고, 적합도를 평가하며, Microsoft Learn 리소스를 활용해 맞춤형 학습 로드맵을 만드는 이력서 → 직무 적합성 평가기입니다.

---

## 아키텍처

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**작동 방식:**
1. 사용자가 이력서와 직무 설명을 붙여넣습니다.
2. **ResumeParser** 가 이력서를 분석하고 JD를 그대로 `[JOB DESCRIPTION PASS-THROUGH]` 섹션에 복사합니다.
3. **JD Agent** 가 전달된 내용을 바탕으로 구조화된 요구 사항을 추출한 다음, `[PARSED RESUME]` 로 전달합니다. `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** 는 `[PARSED RESUME PASS-THROUGH]` 와 `[JD REQUIREMENTS]` 를 비교해 적합도 점수를 산출합니다.
5. **GapAnalyzer** 가 격차를 실용적인 로드맵으로 정리하고 MCP를 통해 실제 Microsoft Learn 링크를 가져옵니다.

---

## 필수 조건

먼저 실습 01을 완료하세요:

- [실습 01 - 단일 에이전트](../lab01-single-agent/README.md)

---

## 파트 1: 모듈을 순서대로 읽기

전체 학습 경로는 다음을 참조하세요:

- [실습 2 문서 - 필수 조건](docs/00-prerequisites.md)
- [실습 2 문서 - 전체 학습 경로](docs/README.md)
- [PersonalCareerCopilot 실행 가이드](PersonalCareerCopilot/README.md)

---

## 파트 2: 워크플로 구축 및 테스트

1. Foundry Toolkit 마법사를 사용해 워크플로 기반 프로젝트의 골격을 생성합니다.
2. `PersonalCareerCopilot/main.py`의 프롬프트 블록과 워크플로 그래프를 작업 공간으로 복사합니다.
3. Agent Inspector로 로컬에서 실행해 네 에이전트와 MCP 도구가 모두 정상인지 확인합니다.
4. 로컬 테스트를 통과하면 호스팅된 에이전트를 Foundry에 배포합니다.

---

## 오케스트레이션 패턴

실습 02에서는 **순차 파이프라인**: 을 사용합니다. 각 에이전트의 출력이 다음 에이전트로 전달되고, 워크플로는 마지막 에이전트의 응답을 반환합니다. 이를 가능하게 하는 패턴은 두 가지입니다:

- **순차 체인** - `WorkflowBuilder` 은 ResumeParser → JD Agent → MatchingAgent → GapAnalyzer를 연결하며, 각 단계에서 한 번씩 `add_edge()` 호출합니다
- **콘텐츠 전달** - 각 에이전트는 직전 에이전트의 출력만 확인하므로, ResumeParser와 JD Agent는 후속 에이전트에 필요한 데이터를 이름이 지정된 전달 섹션에 복사합니다

문서에서는 실습에서 팬아웃을 사용하지 않는 이유도 설명합니다/팬인을 사용하지 않는 이유와 다른 에이전트를 추가해 그래프를 확장하는 방법도 설명합니다.

자세한 내용은 [문서/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**이전:** [실습 01 - 단일 에이전트](../lab01-single-agent/README.md) · **돌아가기::** [워크숍 홈](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->