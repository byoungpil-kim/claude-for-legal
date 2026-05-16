---
name: reg-gap-analysis
description: >
  새로운 또는 변경된 규제를 현재의 개인정보 처리방침 및 실무와 대조하여 갭(gap)을
  출력합니다 — 담당자와 일자가 포함된 갭 목록과 시정 계획을 산출합니다. 새 규제가
  나올 때, 사용자가 "[규제]가 우리에게 영향을 미치는가", "[주 개인정보 보호법]에 대한
  갭 분석", "[규제]에 대한 컴플라이언스 점검"을 묻거나 규제 텍스트를 붙여넣을 때 사용하세요.
argument-hint: "[규제 이름, 또는 규제 텍스트/요약을 붙여넣기]"
---

# /reg-gap-analysis

1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`를 로드합니다 → 개인정보 처리방침 약속, 규제 적용범위(regulatory footprint), DSAR 시스템.
2. 아래 워크플로를 실행합니다.
3. 범위: 그 규제가 적용되는가? (관할권, 임계치, 부문)
4. 요건 추출 → 현재 상태와 대조 → 갭 목록.
5. 담당자, 일자, 우선순위가 포함된 시정 계획.
6. 일자가 붙은 문서로 저장합니다. "갭 없음"의 경우에도 문서화합니다.

```
/privacy-legal:reg-gap-analysis "Colorado Privacy Act"
```

```
/privacy-legal:reg-gap-analysis
[가이던스 / 규제 텍스트 붙여넣기]
```

---

# 규제 대 정책 갭 분석 (Regulation-to-Policy Gap Analysis)

## 목적

한 주가 새로운 개인정보 보호법을 통과시킵니다. ICO가 새 가이던스를 발표합니다. CPPA가 규제를 확정합니다. 무엇인가 움직였습니다 — 그리고 이제 무엇을, 만약 있다면, 변경해야 하는지 알아야 합니다.

이 스킬은 새 요건을 사용자가 현재 하고 있는 것과 대조합니다(`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` → 개인정보 처리방침 약속 + PIA에 문서화된 실무 기준) 그리고 시정 계획이 포함된 갭 목록을 산출합니다.

## 현재 상태 로드

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`를 읽습니다:
- `## Privacy policy commitments` — 공개적으로 약속한 것
- `## Regulatory footprint` — 이미 적용되는 것
- `## DSAR process` → 시스템 목록 — 운영적으로 실제로 하고 있는 것

규제가 적용되지 않는다면(잘못된 관할권, 임계치 미만, 다른 부문) 갭 분석은 한 줄입니다: "적용되지 않음. 이유: [이유]. 조치 불필요."

## 워크플로

### Step 1: 규제 범위 파악

대조하기 전에 답변합니다:

- **적용되는가?** 관할권(거기에 정보주체가 있는가?), 임계치(매출, 사용자 수, 데이터 양), 부문 예외
- **언제?** 시행일, 집행일(종종 더 늦음), 단계적 도입 여부
- **무엇이 실제로 새로운가?** 많은 "새로운" 주 개인정보 보호법은 약간의 변형을 가진 CCPA의 90%입니다. 전체 텍스트가 아니라, 이미 준수하고 있는 것과의 델타(delta)를 식별합니다.

### Step 2: 요건 추출

규제(또는 요약/가이던스)를 읽습니다. 모든 실질적 요건을 개별 항목으로 나열합니다:

| # | Requirement | Citation | Category |
|---|---|---|---|
| 1 | [요건 그대로] | [섹션] | [Notice / Rights / Security / Vendor / Other] |

**카테고리:**
- **Notice** — 사용자에게 알려야 할 것 (개인정보 처리방침 내용)
- **Rights** — 사용자가 요청할 수 있는 것 (DSAR 인접)
- **Security** — 기술적/조직적 조치
- **Vendor** — 프로세서로 흘려보내야 할 것
- **Consent** — 옵트인/옵트아웃 메커니즘
- **Governance** — DPO, 영향평가, 기록 보존

### Step 3: 현재 상태와 대조

각 요건에 대해:

```markdown
### [Requirement #N]: [short name]

**Regulation says:** [requirement, quoted or paraphrased]

**We currently:** [what the config CLAUDE.md / privacy policy / practice shows]

**Gap:** [None | Partial | Full]

**If partial/full gap — what's missing:** [specific]

**Effort to close:** [Policy update only | Product change | Vendor renegotiation |
New process]

**Risk of non-compliance:** [regulatory penalty range, enforcement likelihood,
reputational]
```

### Step 4: 우선순위 부여

모든 갭이 동등하지 않습니다. 다음으로 정렬합니다:

1. **이빨이 있는 강제 기한** — 시행일 + 활발한 집행 + 실제 제재
2. **노력 대 영향 비율** — 정책 문구 업데이트는 저렴; 제품 재구축은 그렇지 않음
3. **이미 절반 끝낸 것** — GDPR에 대해 80% 진행되어 있다면 주 법 델타가 작을 수 있음

### Step 5: 시정 계획

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` `## Outputs`의 작업물 헤더(work-product header)를 앞에 붙입니다(사용자 역할에 따라 다름 — `## Who's using this`를 참조).

> **연구 커넥터 사전 점검.** 시정 계획을 산출하기 전에, 이 세션에서 법률 연구 커넥터에 접근 가능한지 확인합니다 — Westlaw, EUR-Lex / 규제기관 사이트 커넥터, 또는 펌이 구성한 연구 MCP. 이를 CLAUDE.md `## Outputs`에 따라 검토자 노트(reviewer note)에 수집합니다: Step 2 또는 일반 규제 카테고리 연구 단계에서 어떤 커넥터도 결과를 반환하지 않거나(또는 실행 시점에 어떤 것도 구성되어 있지 않을 때), 검토자 노트의 **Sources:** 라인에 기록합니다 — 예: `not connected — cites from training knowledge; the highest-fabrication items in privacy gap analyses are new state-law effective dates, enforcement-begins dates, and article/section pinpoints — spot-check those first`. 인용별 `[model knowledge — verify]` 태그는 인라인으로 유지됩니다. 출력 위에 독립된 배너를 내보내지 마세요.

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs]

## Remediation Plan: [Regulation name]

**Effective date:** [date]
**Enforcement begins:** [date]

### Must-do before enforcement

| Gap | Fix | Owner | Due | Status |
|---|---|---|---|---|
| [gap] | [specific fix] | [name] | [date] | [ ] |

### Should-do (lower risk, not blocking)

[same table]

### Already compliant

[list of requirements where gap = None — useful for the "we're mostly fine" message]

### Accepted gaps (risk-accepted, not fixing)

[if any — with documented rationale and who accepted the risk]
```

## 일반적인 규제 카테고리

델타의 범위를 정할 때, 새 규제를 대략적인 카테고리에 두고 그 다음 세부 사항을 연구하는 것이 도움이 됩니다:

- **기준 데이터 보호 / 개인정보 보호법** — 한 관할권의 개인정보 처리 활동에 대한 광범위한 적용 범위
- **부문 특정 오버레이** — 의료, 금융, 아동, 교육, 고용 등
- **AI 특정 체제** — 투명성, 영향평가, 또는 자동화된 의사결정에 대한 거버넌스
- **데이터 브로커 / 광고기술 체제** — 등록, 옵트아웃, 삭제 메커니즘
- **침해사고 통지 체제** — 독립형 또는 더 광범위한 법에 내장됨
- **국경 간 이전 체제** — 적정성, 메커니즘, 평가 요건

새 규제와 관련된 각 카테고리에 대해, 갭 분석을 작성하기 전에 **현재 시점에 운영되는 요건을 연구합니다**. 1차 자료를 인용합니다. 최신성을 검증합니다 — 새 주 법은 각 입법 회기마다 시행되고, 규제기관은 주어진 통제에 대해 "준수"가 의미하는 바를 바꾸는 해석 가이던스를 발표합니다. 확인하지 않은 규칙을 단정짓기보다는 불확실성을 변호사의 검증을 위해 플래그합니다.

> **조용한 보충 금지(No silent supplement).** 구성된 법률 연구 도구(Westlaw, 규제기관 데이터베이스, 또는 펌 플랫폼)에 대한 연구 쿼리가 규제, 가이던스 문서, 또는 집행 조치에 대해 결과가 거의 없거나 없게 반환되는 경우, 발견한 것을 보고하고 멈춥니다. 묻지 않고 웹 검색이나 모델 지식으로 갭을 채우지 **마세요**. 이렇게 말합니다: "[도구]에서 [N]개의 결과가 검색되었습니다. [체제 / 주제]에 대한 적용 범위가 얇아 보입니다. 옵션: (1) 검색 쿼리를 넓힌다, (2) 다른 연구 도구를 시도한다, (3) 웹 검색 — 결과는 `[web search — verify]`로 태그될 것이며 의존하기 전에 발급 권한과 대조되어야 합니다, 또는 (4) 미검증으로 플래그하고 멈춥니다. 어느 것을 원하십니까?" 변호사가 더 낮은 신뢰도의 자료를 받아들일지 결정합니다.
>
> **출처 귀속 계층화 (Source attribution tiering).** 갭 분석의 모든 인용에 그 출처를 태그합니다. 모델-지식 인용의 경우, 단일한 포괄적 "verify" 태그가 아니라 세 가지 계층 중 하나를 사용합니다:
>
> - `[settled]` — 변경되지 않았을 가능성이 있는 안정적이고 잘 알려진 법령 및 규제 참조(예: GDPR Art. 33, CCPA § 1798.100, FTC Act § 5). 그래도 제출 전에 검증해야 하지만, 우선순위는 낮습니다.
> - `[verify]` — 실제이지만 검증되어야 할 모델-지식 인용: 특정 시행 규정, 기관 가이던스, 사건 판결, 임계치, 시행일, 새로 제정된 주 법령.
> - `[verify-pinpoint]` — 핀포인트 인용(특정 하위절 글자, 권/페이지 번호, 단락 번호, 규제 하위부 참조)은 가장 높은 조작 위험을 가지며 항상 1차 자료와 대조하여 검증되어야 합니다.
>
> 도구로 검색된 인용은 그 출처 태그(`[Westlaw]`, `[issuing authority site]`, 또는 MCP 도구 이름)를 유지합니다; 웹 검색 인용은 `[web search — verify]`로 유지됩니다; 사용자가 제공한 인용은 `[user provided]`로 유지됩니다. 계층화는 실제 검증 작업을 부각시킵니다 — 모든 것을 검증하는 사람은 아무것도 검증하지 않습니다. 태그를 절대 제거하거나 축소하지 마세요.

## 다른 스킬과의 통합

**PIA 생성에서:** PIA가 개인정보 처리방침 불일치를 플래그함 → 그것들이 알려진 갭으로 여기에 공급됨.

**regulatory-legal 플러그인으로(설치된 경우):** 이 스킬은 수동 버전입니다. 모니터 플러그인은 피드를 감시하고 무엇인가 변할 때 이 분석을 자동으로 트리거합니다.

## 출력

일자가 붙은 마크다운 문서로 저장합니다. 시정 계획 표가 트래커가 됩니다 — 항목이 닫힐 때 상태를 업데이트합니다.

갭 분석이 "갭 없음, 우리는 준수하고 있음"으로 결론이 나더라도, 그래도 문서를 작성하세요 — 나중에 살펴봤다는 유용한 증거가 됩니다.

**인용 검증 노트로 마무리합니다:**

> 이 출력의 인용은 AI 모델에 의해 생성되었으며 1차 자료와 대조하여 검증되지 않았습니다. 어떤 규제, 법령, 가이던스, 또는 집행 조치에 의존하기 전에, 법률 연구 도구(Westlaw, 사용자 펌의 연구 플랫폼, 또는 발급 권한의 웹사이트)와 대조하여 정확성과 현재 상태를 확인하세요. AI가 생성한 인용은 때때로 조작되거나 잘못 인용됩니다. 각 인용의 출처 태그(예: `[web search — verify]`)는 그것이 어디서 왔는지 보여줍니다; `verify` 태그는 더 높은 조작 위험을 동반하며 먼저 확인되어야 합니다.

## 다음 단계 결정 트리로 마무리

CLAUDE.md `## Outputs`에 따라 다음 단계 결정 트리로 마무리합니다. 옵션을 이 스킬이 방금 산출한 것에 맞춰 커스터마이즈합니다 — 다섯 개의 기본 가지(X를 초안 작성, 상부 보고, 더 많은 사실 수집, 관망, 다른 것)는 출발점이지 고정이 아닙니다. 트리가 출력이고; 변호사가 선택합니다.

## 이 스킬이 하지 않는 것

- 모호한 규제 언어를 권위 있게 해석하지 않습니다. 규제가 불분명할 때 그렇다고 말합니다: "Section X는 [A] 또는 [B]로 읽을 수 있습니다. [A]가 보수적 해석입니다. 이것이 중요하면 외부 자문 변호사를 제안합니다."
- 규제 변화를 능동적으로 추적하지 않습니다. 사용자가 변경을 가리킬 때 실행됩니다. 능동적 모니터링을 위해서는 regulatory-legal 플러그인을 참조하세요.
- 수정을 구현하지 않습니다. 계획합니다.
