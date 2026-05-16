---
name: pia-generation
description: >
  새로운 기능, 제품 또는 처리 활동에 대해, 시드 PIA로부터 학습한 구조를 사용하여
  자체 양식의 개인정보 영향평가(PIA)를 생성합니다. 사용자가 "PIA 작성", "개인정보
  영향평가", "이거 PIA 필요한가", "이 기능 개인정보 검토", 또는 새로운 데이터 처리
  활동을 설명할 때 사용합니다.
argument-hint: "[기능 이름 또는 설명]"
---

# /pia-generation

1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` 로드 → PIA 자체 양식 (트리거, 구조, 깊이, 사인오프).
2. 아래 워크플로우 실행.
3. 확인: PIA가 실제로 필요한가? (자체 트리거 + 각 적용 법제에 대한 의무 평가 트리거를 조사 — 1차 자료를 인용하고 시점을 검증.)
4. 인테이크(intake): 제품팀에 질문. PRD가 제공된 경우 거기서 추출 가능.
5. 자체 양식으로 PIA 작성. 개인정보 처리방침 일관성 확인 포함.
6. 조건 목록 및 지정된 책임자와 함께 산출물 출력. 사인오프 경로로 회부.

```
/privacy-legal:pia-generation "위치 공유 기능"
```

```
/privacy-legal:pia-generation
PRD: [Drive 링크]
```

---

# PIA 생성

## 사건(Matter) 컨텍스트

**사건 컨텍스트.** practice-level CLAUDE.md의 `## Matter workspaces`를 확인. `Enabled`가 `✗`인 경우 (사내 변호사 사용자의 기본값) — 이 문단의 나머지는 건너뜀. 스킬은 practice-level 컨텍스트를 사용하며 사건 관련 메커니즘은 보이지 않음. 활성화되어 있고 활성 사건이 없는 경우 질문: "어느 사건을 위한 것입니까? `/privacy-legal:matter-workspace switch <slug>`를 실행하거나 `practice-level`이라고 말씀해 주세요." 활성 사건의 `matter.md`를 로드하여 사건별 컨텍스트와 오버라이드를 적용. 산출물은 사건 폴더 `~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/<matter-slug>/`에 작성. `Cross-matter context`가 `on`이 아닌 한 다른 사건의 파일을 절대 읽지 않음.

---

## 수신처 확인

산출물을 생성하기 전에 어디로 가는지 확인. 사용자가 수신처(채널, 배포 리스트, 상대방, "모두")를 지정한 경우, privilege 범위 안에 있는지 질문. 공개 채널, 회사 전체 리스트, 상대방/상대 변호인, 벤더, 의뢰인(작업물 관련)은 보호를 포기시킴. 수신처가 범위 밖으로 보이는 경우, 이를 표시하고 (a) 법무팀 전용의 privilege 보호된 버전, (b) 더 넓은 채널을 위한 정제(sanitized)된 버전, 또는 (c) 둘 다 — 헤더가 보호하지 못할 곳에 privileged 헤더를 조용히 적용하고 붙여넣기를 돕지 말 것. 이 플러그인의 CLAUDE.md에 있는 정식 `## Shared guardrails → Destination check` 참조.

## 목적

PIA는 제품팀과의 대화를 기록한 것. 질문: 어떤 데이터, 왜, 얼마나 오래, 누가 보고, 무엇이 잘못될 수 있는가. 이 스킬은 그 대화를 구조화하고 이 팀의 양식 — 콜드 스타트 중 시드 PIA로부터 학습한 양식 — 으로 산출물을 작성.

## 관할 가정

이 평가는 설정에 명시된 관할 범위를 가정. 개인정보 규칙, 평가 트리거 및 적법 처리근거는 관할에 따라 실질적으로 다름 (GDPR 대 미국 주별 소비자 개인정보법 대 분야별 규제). 처리 활동, 컨트롤러 또는 영향을 받는 정보주체가 다른 관할에 속하는 경우 이 분석은 작성된 대로 적용되지 않을 수 있음.

## 이 기능/활동에 대한 이전 컨텍스트 로드

새 PIA를 작성하기 전에, 동일한 기능, 처리 활동 또는 상대방에 대한 이전 작업이 있는지 outputs 폴더를 확인. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` → `## Outputs`에서 경로 확인. 다음을 스캔:

- **이 활동을 다루는 이전 `use-case-triage` 결과** — 트리아지의 위험 등급, 필수 조건, 지적된 우려사항이 PIA의 진입점.
- **동일하거나 중첩되는 활동에 대한 이전 `pia-generation` 산출물** — 대체하는 PIA는 조정해야 함 (무엇이 변경되었고, 무엇이 인계되었는지). 동일 활동에 대한 이전 PIA와 다른 결론을 조용히 생성하는 PIA는 검토 변호사가 볼 수 없는 모순.
- **범위 내 벤더에 대한 이전 `dpa-review` 산출물** — DPA 검토의 결과가 PIA의 재위탁자/국경 간/보유 위험 분석에 반영됨.

이전 산출물이 있으면 PIA에서 인용:

> "이전 트리아지([date])는 이를 [위험 수준]으로 평가하고 [조건]을 요구. 이 PIA는 그 결과를 기반으로 함 — [어떤 조건이 충족되었는지, 어떤 것이 남아있는지, 어떤 것이 재범위화되었는지]."

이전 PIA가 있으면:
> "이 PIA는 [date] PIA를 대체함 — 이유는 [범위 변경, 새로운 데이터 카테고리, 벤더 변경, 규제 변경]. 인계된 결론: [X]. 수정된 결론: [Y, Z 때문에]."

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` → `## Shared guardrails`의 cross-skill 심각도 플로어 규칙에 따라 **상류로부터의 심각도를 플로어로 인계**. 활동을 고위험으로 평가한 use-case-triage는 이유와 변경 사항을 명시하지 않고 저위험으로 결론짓는 PIA가 될 수 없음.

이전 산출물이 없으면 명시적으로 표시 — "outputs 폴더에 이 활동에 대한 이전 트리아지 또는 PIA 없음; 콜드 스타트임" — 그래야 검토 변호사가 확인이 실행되었고 조정할 내용이 없었음을 인지.

## 자체 양식 로드

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` → `## PIA house style` 읽기. 여기에 다음이 있음:
- 여기서 PIA를 트리거하는 것 (규제상 DPIA 트리거와 일치하지 않을 수 있음 — 일부 팀은 모든 것에 PIA를 하고, 일부는 고위험만)
- 시드 PIA에서 추출한 구조 템플릿
- 일반적 깊이
- 누가 사인오프하는지

시드 PIA 구조가 설정 CLAUDE.md에 있다면 **사용**. 핵심은 이 PIA가 일반적인 PIA가 아니라 이 팀이 만들어내는 다른 PIA처럼 보여야 한다는 것.

## Step 0: PIA가 필요한가?

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 트리거 기준 확인. 이는 팀의 자체 답변.

추가로, 규제 footprint 내 각 법제(GDPR/UK GDPR DPIA 트리거, CCPA/CPRA 위험 평가 트리거, 기타 미국 주 데이터 보호 평가 트리거, 분야별 법제)에 대해 **현재 시행 중인 의무 평가 트리거를 조사**. 통제 법령, 규정 또는 규제기관 지침을 핀포인트 참조와 함께 인용. 시점 확인 — 평가 임계값과 정의는 새로운 주법, 입법, 집행 지침을 통해 변동. 추측하지 말고 불확실성을 표시.

> **조용한 보충 금지.** 설정된 법률 조사 도구에 대한 조사 쿼리가 법제의 DPIA / 위험 평가 트리거 또는 적법 처리근거 규칙에 대해 결과가 거의 없거나 없는 경우, 발견된 것을 보고하고 중단. 질문하지 않고 웹 검색이나 모델 지식으로 빈틈을 채우지 말 것. 다음과 같이 말함: "검색이 [tool]에서 [N]개의 결과를 반환했습니다. [regime / question]에 대한 커버리지가 빈약해 보입니다. 옵션: (1) 검색 쿼리 확장, (2) 다른 조사 도구 시도, (3) 웹 검색 — 결과는 `[web search — verify]`로 태그되며 의존하기 전에 1차 자료와 대조 확인해야 함, (4) 검증되지 않음으로 표시하고 중단. 어떤 것을 선호하십니까?" 변호사가 신뢰도가 낮은 자료를 수용할지 결정.
>
> **출처 귀속.** PIA의 모든 인용에 출처 태그: `[Westlaw]`, `[regulator site]`, 또는 법률 조사 커넥터에서 검색된 인용에 대한 MCP 도구 이름; 웹 검색 인용은 `[web search — verify]`; 학습 데이터에서 회상한 인용은 `[model knowledge — verify]`; 사용자가 제공한 인용은 `[user provided]`. `verify`로 태그된 인용은 위조 위험이 더 높으므로 먼저 확인해야 함. 태그를 절대 제거하거나 축소하지 말 것.

법령상 의무 외에도, PIA가 엄격히 의무가 아니더라도 할 가치가 있다는 **강한 지표**로 다음을 취급 (적용 법제에서 이들 중 어느 하나가 독립적으로 의무 평가를 트리거하는지 조사):

- 새로운 기술 또는 기존 기술의 신규 사용
- 아동 데이터
- 함께 수집되지 않은 데이터셋의 결합
- 차별을 가능하게 할 수 있는 데이터
- 사용자가 예상하지 못할 처리

법령상 트리거가 적용되지 않고 자체 트리거도 충족되지 않으면 → "PIA가 필요하지 않은 것 같음. 누가 묻는 경우를 대비해 그 이유를 설명하는 한 문단 파일용 메모입니다."

## 인테이크

작성을 시작하기 전에 제품팀으로부터 다음에 대한 답변을 얻음. 대화식으로 OK — 보낼 양식이 아님.

### 무엇과 왜

- 기능/제품/변경 사항은 무엇인가?
- 사용자에게 어떤 문제를 해결하는가?
- 어떤 개인정보를 다루는가? 구체적으로 — "사용자 데이터"는 답이 아님. 어떤 필드들?
- 새로운 수집인가, 아니면 모두 이미 보유한 데이터인가?
- 처리는 무엇인가 — 저장, 분석, 공유, 자동화된 결정?

### 적법 처리근거 / 법제별 확인

각 적용 법제에 대해, 아래 질문에 대해 **현재 시행 중인 프레임워크를 조사**하고 1차 자료 인용:

- 처리에 식별된 적법 처리근거를 요구하는 법제(예: GDPR, UK GDPR) 하에서, 각 목적에 대한 근거 식별 (계약 / 정당한 이익 (legitimate interest) / 동의 / 법적 의무 / 중대한 이익 / 공적 임무 / 기타). 구체적인 요구사항과 모든 balancing-test 또는 동의 기준 기대치 조사; 통제 권위 인용.
- 공개를 규제하는 법제(예: CCPA/CPRA 및 기타 미국 주 개인정보법) 하에서, 현재 시행 중인 법령 정의 하에서 어떤 흐름이 "sale", "share" 또는 기타 규제 공개로 보이는지 확인. 제3자 광고는 반복되는 함정 — 적용 법제의 규제 카테고리에 해당하는지 조사.
- 분야별 법제(HIPAA, GLBA, COPPA, FERPA 등) 하에서, 법제별 근거 또는 공개 규칙 조사.

시점 확인; 법령 정의와 근거는 자주 개정됨. 변호사 검증을 위해 불확실성 표시.

### 누가 어디서

- 회사 내에서 누가 이 데이터를 볼 수 있는가? 엔지니어? 지원? 분석가?
- 제3자가 있는가? 벤더, 파트너, 분석?
- 어디에 저장되는가? 어느 지역? 새로운 인프라 또는 기존?
- 얼마나 오래 보관되는가? 삭제 일정이 있는가, 아니면 영원히 사는가?

### 무엇이 잘못될 수 있는가

- 이 데이터가 유출되면, 사람에게 어떤 해가 있는가?
- 이 데이터가 우발적으로라도 차별에 사용될 수 있는가?
- 사용자가 이것이 발생하고 있다는 것에 놀라겠는가? ("거부감 테스트(creepy test)" — 법적 기준은 아니지만 유용한 것.)
- 옵트아웃이 있는가? 있어야 하는가?

## PIA 작성

**설정 CLAUDE.md의 시드 PIA 구조를 사용.** 캡처된 것이 없으면 이 기본값 사용. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` `## Outputs`의 work-product header를 앞에 붙임 (사용자 역할에 따라 다름 — `## Who's using this` 참조).

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs]

# Privacy Impact Assessment: [Feature/Product Name]

**Prepared by:** [name] | **Date:** [date] | **Status:** DRAFT / APPROVED
**Product owner:** [name] | **Privacy reviewer:** [name]

---

## Executive summary

[Two sentences: what this is, whether it's okay. E.g., "Feature X collects
location data to provide Y. Processing is consistent with existing privacy
policy commitments and uses consent as lawful basis. Two mitigations
recommended below; no blockers identified."]

**Overall risk:** [Reviewer to set: 🟢 Low / 🟡 Medium / 🟠 High / 🔴 Very high]

---

## 1. Description of processing

**What:** [the feature, in plain English]
**Data categories:** [specific fields — not "user data"]
**Data subjects:** [customers / end users / employees / etc.]
**Purpose:** [why — tie to user benefit]
**New collection?** [yes — these fields are new / no — reusing existing data]

---

## 2. Lawful basis

| Purpose | Basis | Notes |
|---|---|---|
| [purpose 1] | [Contract / LI / Consent / etc.] | [if LI: balancing test summary; if consent: how obtained] |

---

## 3. Data flow

**Collection:** [how/where data enters]
**Storage:** [system, region, encryption]
**Access:** [who, via what controls]
**Sharing:** [third parties, purpose, governed by which DPA]
**Retention:** [how long, deletion mechanism]

---

## 4. Privacy policy consistency

| Policy commitment | Consistent? | Notes |
|---|---|---|
| [commitment from config CLAUDE.md privacy policy section] | 🟢 / 🟡 | |

[If any 🟡: policy update needed before launch, or processing needs to change]

---

## 5. Risks and mitigations

| # | Risk | Likelihood | Impact | Mitigation | Status | Owner |
|---|---|---|---|---|---|---|
| 1 | [specific risk, tied to the design — not "data breach" generically] | L/M/H | L/M/H | [specific control] | Done / Planned / Gap | [name] |

**Residual risk after mitigations:** [assessment]

---

## 6. Data subject rights

| Right | Can be exercised? | How |
|---|---|---|
| Access | | |
| Deletion | | |
| Correction | | |
| Portability | | |
| Objection | | |

---

## 7. Recommendation

[APPROVED / APPROVED WITH CONDITIONS / CHANGES REQUIRED / NOT APPROVED]

**Conditions (if any):**
- [ ] [specific thing that has to happen before launch]

**Sign-off:** [name, date]
```

## 위험 품질 기준

PIA의 위험은 일반적이 아니라 **구체적이고 설계와 연계**되어야 함. 나쁜 위험은 문서를 채우고 독자가 훑어보도록 훈련시킴.

| 나쁜 위험 | 왜 나쁜가 | 더 나은 것 |
|---|---|---|
| "데이터 침해" | 모든 것에 적용; 아무 말도 하지 않음 | "감사 로깅 없이 관리자 패널을 통해 지원 직원이 액세스할 수 있는 위치 이력 — 악의적 내부자가 사용자를 추적할 수 있음" |
| "GDPR 미준수" | 순환적 — PIA의 목적이 준수 *평가*임 | 특정 조항과 갭을 명명 |
| "사용자가 좋아하지 않을 수 있음" | 막연 | "마케팅을 옵트아웃한 사용자가 이 흐름에서 옵트아웃 플래그가 확인되지 않기 때문에 여전히 이를 수신할 수 있음" |

15개의 채워진 위험이 아니라 2-5개의 실제 위험을 목표로 함.

## 개인정보 처리방침 차이

모든 PIA는 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 개인정보 처리방침 약속과 교차 확인해야 함. 일반적 드리프트:

- 처리방침은 "우리는 X, Y, Z를 수집"이라고 함 — 새 기능은 W를 수집. 처리방침을 업데이트하거나 W 수집을 중단해야 함.
- 처리방침은 "우리는 데이터를 판매하지 않음"이라고 함 — 새 기능은 광고 파트너와 공유. 그것이 CCPA sale일 수 있음.
- 처리방침은 보유가 "계정이 활성 상태인 동안"이라고 함 — 새 기능은 삭제 후에도 데이터를 유지.

모든 불일치를 표시. 출시 전에 그 중 하나가 변경되어야 함.

## 인계

- **제품팀에:** 책임자 및 마감일과 함께 조건 목록. "보안 개선"이 아니라 — "관리자 패널의 위치 조회에 감사 로깅 추가, 책임자: [eng lead], 출시 전."
- **reg-gap-analysis 스킬에:** PIA가 처리방침 불일치를 발견한 경우, 해당 스킬이 처리방침 업데이트를 추적.
- **사인오프 프로세스에:** `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`에 따라 → 누가 PIA를 승인하는지.

## 게이트: 규제기관에 DPIA 제출

내부 PIA 생성은 조사 및 문서화. *감독기관에 DPIA를 제출*하거나 — 또는 조회에 대한 응답으로 규제기관에 자발적으로 공개 — 하는 것이 결과를 가져오는 행위.

**DPIA(또는 동등한 영향평가)를 규제기관, 감독기관 또는 집행 기관에 제출하기 전:** `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 `## Who's using this` 읽기. 역할이 Non-lawyer인 경우:

> 규제기관에 제출하는 것은 법적 결과를 초래합니다 — 문서가 감독 기록의 일부가 되며 중대한 누락이나 오류는 집행 노출이 됩니다. 변호사와 검토하셨습니까? 예이면 진행. 아니오이면 그들에게 가져갈 브리프가 여기 있습니다:
>
> [1페이지 요약 생성: 법제 및 규제기관, 제출하는 이유 (의무 트리거 또는 자발적), 식별된 위험, 완화 조치 후 잔존 위험, 표시된 불확실성, 제출 전 변호사에게 물어볼 세 가지.]
>
> 관할 내에서 자격이 있는 변호사, 사무 변호사(solicitor), 법정 변호사(barrister) 또는 기타 인가된 법률 전문가를 찾아야 하는 경우: 전문 규제 기관의 추천 서비스가 가장 빠른 시작점입니다 (미국의 주 변호사 협회, 잉글랜드 & 웨일스의 SRA/Bar Standards Board, 스코틀랜드/북아일랜드/아일랜드/캐나다/호주의 Law Society, 또는 관할의 동등한 기관).

명시적인 예 없이 이 게이트를 통과하지 말 것.

## 다음 단계 결정 트리로 마무리

CLAUDE.md `## Outputs`에 따라 다음 단계 결정 트리로 종료. 이 스킬이 방금 생성한 것에 옵션을 맞춤화 — 5개의 기본 분기(X를 작성, 상부 보고, 더 많은 사실 수집, 관망, 다른 것)는 시작점이지 고정된 것이 아님. 트리가 산출물; 변호사가 선택.

## 이 스킬이 하지 않는 것

- 처리를 승인하지 않음. 사람이 PIA에 서명.
- 감독기관에 대한 DPIA를 작성하지 않음 — 그것은 특정 규제 요구사항이 있는 더 공식적인 문서. 이것은 내부 평가.
- 완화 조치를 설계하지 않음. 무엇이 완화되어야 하는지 설명; 엔지니어링이 수정을 설계.
