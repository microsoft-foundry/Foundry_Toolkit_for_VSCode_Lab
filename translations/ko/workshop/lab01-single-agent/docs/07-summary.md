# 모듈 7 - 요약 및 다음 단계

⏱️ ~5분

**축하합니다!** 여러분은 Microsoft Foundry와 VS Code용 Foundry Toolkit을 사용해 호스팅 AI 에이전트를 빌드하고 테스트한 뒤 (경로 A를 선택한 경우) 배포했습니다.

---

## 빌드한 내용

다음과 같은 기능을 갖춘 **"임원도 이해할 수 있는 설명"** 에이전트입니다.
- HTTP를 통해 기술 인시던트 보고서나 운영 업데이트를 수신합니다 (`POST /responses`)
- 이를 쉬운 표현으로 된 임원용 요약으로 변환합니다
- 구조화된 출력 형식을 따릅니다 (발생한 일 / 비즈니스 영향 / 다음 단계)
- 주제에서 벗어난 요청과 프롬프트 인젝션 시도를 거부합니다
- Microsoft Foundry Agent Service에서 컨테이너화된 호스팅 에이전트로 실행됩니다

---

## 학습한 주요 개념

| 개념 | 실습한 내용 |
|---------|-------------------|
| **Agent Framework 아키텍처** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` 파이프라인 |
| **호스팅 에이전트 수명 주기** | 스캐폴딩 → 구성 → 로컬 테스트 → 배포 → 클라우드에서 확인 |
| **시스템 프롬프트 엔지니어링** | 역할, 대상, 출력 형식, 규칙, 안전 제약 조건 및 예시 |
| **로컬 환경과 호스팅 환경의 차이** | ID (개인 자격 증명과 관리 ID), 엔드포인트, 네트워크 경로 |
| **안전 경계** | 프롬프트 인젝션 방어, 역할 준수, 예외 상황의 적절한 처리 |
| **Foundry Toolkit 워크플로** | 프로젝트 생성, 모델 배포, 에이전트 스캐폴딩, Agent Inspector, 원클릭 배포 |

---

## 완료한 내용

### 경로 A (Foundry 구독)

- [x] Foundry Toolkit을 설정하고 배포된 모델이 있는 Foundry 프로젝트를 만들었습니다
- [x] 자동 생성된 프로젝트 구조로 호스팅 에이전트를 스캐폴딩했습니다
- [x] 안전 규칙이 포함된 구조화된 에이전트 지침을 작성했습니다
- [x] 3가지 기능 시나리오로 로컬 테스트를 수행했습니다 (Agent Inspector)
- [x] Foundry Agent Service에 배포했습니다 (컨테이너화된)
- [x] 클라우드 플레이그라운드에서 4가지 엣지 케이스/안전성 테스트로 검증했습니다

### 경로 B (Foundry Local)

- [x] 로컬 모델 엔드포인트를 사용하도록 Foundry Toolkit을 설정했습니다
- [x] 호스팅 에이전트 프로젝트를 스캐폴딩했습니다
- [x] 안전 규칙이 포함된 구조화된 에이전트 지침을 작성했습니다
- [x] 3가지 기능 시나리오로 로컬 테스트를 수행했습니다
- [x] 클라우드 리소스 없이 에이전트 동작을 검증했습니다

---

## 다음 단계

### 계속 학습하기

| 리소스 | 설명 |
|----------|-------------|
| **[실습 02 - 다중 에이전트 오케스트레이션](../../lab02-multi-agent/docs/README.md)** | 4개 에이전트 워크플로 빌드 (이력서 → 직무 적합성 평가기) 오케스트레이션 패턴 적용 |
| **[에이전트에 도구 추가](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | 도구 카탈로그를 통해 API, 데이터베이스 또는 사용자 지정 함수를 연결합니다 |
| **[지식 추가 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 문서, 벡터 저장소 또는 Bing 검색을 통해 에이전트가 근거를 바탕으로 답하도록 합니다 |
| **[Microsoft Foundry 설명서](https://learn.microsoft.com/azure/foundry/)** | 전체 플랫폼 참조 |
| **[Agent Framework SDK 참조](https://learn.microsoft.com/agent-framework/)** | 다음에 대한 API 문서 `agent-framework` 패키지 |
| **[Foundry Toolkit - 새로운 기능](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 확장 릴리스 정보 및 변경 로그 |

### 에이전트 확장 아이디어

- **날짜 도구 추가** - 요약에 "오늘 기준" 맥락을 포함하도록 합니다
- **인시던트 데이터베이스 연결** - 도구 함수를 통해 실제 인시던트 세부 정보를 가져옵니다
- **Bing 기반 정보 도구 추가** - 추가 맥락을 위해 에이전트가 최신 뉴스를 조회하도록 합니다
- **다른 모델 사용해 보기** - 다음을 비교합니다 `gpt-4.1` 대 `gpt-4.1-mini` 출력 품질
- **Foundry를 사용해 평가** - 평가 기능을 사용해 대규모로 에이전트 품질을 측정합니다

### 경로 B 사용자: 클라우드 배포로 업그레이드

클라우드에 배포할 준비가 되면 다음을 수행하세요.
1. Azure 구독 만들기 ([azure.microsoft.com/무료](https://azure.microsoft.com/free/))
2. 완료 [모듈 01, 설정](01-setup.md#step-2-set-up-based-on-your-access) (프로젝트 만들기, 모델 배포, RBAC 할당)
3. 업데이트 `.env` Foundry 프로젝트 엔드포인트와 모델 배포 이름으로
4. 다음부터 이어서 진행 [모듈 05 - Foundry에 배포](05-deploy-to-foundry.md)

---

## 리소스 정리 (선택 사항)

이 워크숍에서 만든 Azure 리소스를 제거하려면 다음과 같이 하세요.

### 옵션 1: 리소스 그룹 삭제 (모든 항목이 제거됩니다)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 옵션 2: 호스팅 에이전트만 삭제

1. 열기 [ai.azure.com](https://ai.azure.com) → 프로젝트 → <strong>빌드</strong> → <strong>에이전트</strong>.
2. 에이전트를 클릭한 다음 **삭제를 클릭합니다**.

### 옵션 3: 모델 배포 삭제

1. Foundry 사이드바에서 프로젝트를 펼친 다음 <strong>모델</strong>.
2. 모델 배포를 마우스 오른쪽 단추로 클릭한 다음 **삭제를 클릭합니다**.

> **비용 참고:** 호스팅 에이전트에는 실행 중일 때만 비용이 발생합니다. 에이전트를 중지하거나 삭제하면 지속적으로 발생하는 요금은 없습니다. 모델 배포에는 예약 용량에 대한 소액의 요금이 발생할 수 있으므로, 더 이상 사용하지 않는다면 삭제하세요.

---

**이전:** [06 - 플레이그라운드에서 확인](06-verify-in-playground.md) · **다음:** [08 - 문제 해결 (참조) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->