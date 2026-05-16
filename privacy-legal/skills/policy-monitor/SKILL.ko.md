---
name: policy-monitor
description: >
  개인정보 처리방침을 실무와 일치하도록 유지합니다. 두 가지 모드: 정책 드리프트를
  찾기 위해 저장된 PIA, DPA 검토, 트리아지 결과를 주간 스윕(sweep)하거나, 제안된
  새 관행에 대한 직접 질의. 사용자가 "우리 처리방침이 이걸 다루나", "X를 시작하려
  하는데 처리방침을 업데이트해야 하나", "policy monitor 실행", "policy sweep" 또는
  개인정보 처리방침이 팀이 실제로 하는 일과 더 이상 일치하지 않는 부분을 찾고자 할
  때 사용.
argument-hint: "[제안된 새 관행 설명 — 또는 생략 / 크롤 모드에 --sweep 사용]"
---

# /policy-monitor

**스윕 모드** (인수 없음 또는 `--sweep`):
1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` 읽기 → outputs 폴더 경로, 처리방침 문서, 마지막 스윕 날짜.
2. 아래 워크플로우 실행. 마지막 스윕 이후의 파일에 대해 outputs 폴더 스캔.
3. 각 산출물에 대해: 승인된 관행 추출 → 현재 처리방침 약속과 차이.
4. 갭 분류: REQUIRED (처리방침이 현재 관행을 잘못 표현) vs ADVISABLE (처리방침 침묵).
5. 각 갭에 대해: 현재 처리방침 인용, 갭 설명, 제안 문구 초안.
6. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 Last policy sweep 날짜 업데이트.

**직접 질의 모드** (설명 인수 있음):
1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` 읽기 → 현재 처리방침 약속 + 실제 처리방침 문서.
2. 제안된 관행 파싱. 처리방침과 차이: 데이터 카테고리, 목적, 제3자, 보유, 사용자 권리, 공개.
3. 출력: 커버됨 / 누락됨 / 충돌 + 각 갭에 대한 제안 문구 + 타이밍 권고.

**스케줄:** `/privacy-legal:policy-monitor`를 주간으로 실행하기 위해 본인의 스케줄러(캘린더, 작업 관리자, 또는 CI)에 정기 알림 설정. 예약 실행에는 이 플러그인에 번들되지 않은 예약 작업 통합이 필요.

```
/privacy-legal:policy-monitor
/privacy-legal:policy-monitor "행동 데이터를 사용하여 온보딩 이메일을 개인화하기 시작하려 합니다"
```

---

# 개인정보 처리방침 모니터

## 목적

개인정보 처리방침은 실무와 한 방향으로 드리프트(drift)함: 실무는 앞으로 나아가고, 처리방침은 뒤에 머묾. PIA가 새로운 데이터 카테고리를 승인. 어디에도 나열되지 않은 재위탁자와 DPA가 체결됨. 트리아지 결과가 처리방침이 아직 하지 않은 공개 요구사항이 있는 새로운 사용 사례를 조건부로 표시. 몇 달 후 누군가 처리방침을 읽고 그것이 실제로 일어나는 일을 반영하지 않음.

이 스킬은 드리프트가 문제가 되기 전에 잡아냄 — outputs 폴더를 주간으로 크롤하거나, 또는 직접 질문에 답하여: "우리는 X를 시작하려고 합니다, 그것이 처리방침에 무엇을 의미합니까?"

산출물은 항상 동일: 여기 갭이 있습니다, 여기 제안 문구가 있습니다.

---

## 현재 상태 로드

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md` 읽기:
- `## Who we are` → `## Regulatory footprint` — 범위 내 법제 (GDPR, CCPA / CPRA / 기타 주 소비자 개인정보, GLBA, HIPAA, FERPA, COPPA, VPPA, CPNI 등)
- `## Privacy policy commitments` — 게시된 처리방침에서 추출된 약속
- `## Outputs` — outputs 폴더 경로, 처리방침 문서 위치, 마지막 스윕 날짜

`## Outputs`에 `[PLACEHOLDER]`가 포함된 경우:
> "아직 outputs가 설정되지 않았습니다. 여전히 직접 질의 확인을 실행할 수 있습니다 —
> 계획 중인 것을 설명해 주시면 현재 처리방침과 차이를 확인하겠습니다. 크롤 스윕을
> 활성화하려면 `/privacy-legal:cold-start-interview`를 실행하고 outputs 폴더 경로를
> 제공하세요."

`## Outputs` → **Privacy policy document**의 경로에서 실제 개인정보 처리방침 문서를 읽음. 설정 CLAUDE.md의 약속은 요약일 뿐; 실제 문서가 편집을 제안하기 위한 정본.

### 개인정보 약속은 여러 표면에 존재 — 모두 스윕

웹사이트 개인정보 처리방침은 하나의 표면. 현대의 개인정보 프로그램은 규제기관이 적극적으로 불일치를 조사하는 적어도 네 곳 이상의 다른 곳에서 구속력 있는 약속을 함:

1. **쿠키 동의 배너 / CMP.** 동의 관리 플랫폼 (CMP)은 특정 쿠키 카테고리와 목적을 약속. 개인정보 처리방침이 "분석 쿠키를 사용"이라고 하고 CMP가 "엄격히 필요한 것만" 제공하면 충돌이 있음. EU DPA와 FTC 모두 CMP 잘못 설정에 대해 집행한 바 있음.
2. **앱스토어 개인정보 라벨.** Apple App Privacy ("영양표시 라벨 (nutrition label — App Store privacy label)")와 Google Data Safety는 자가 선언이며 FTC가 집행. 개인정보 처리방침을 업데이트하지만 App Store 라벨을 업데이트하지 않은 회사는 중대하고 규제기관이 볼 수 있는 불일치를 가짐. 확인: 라벨이 마지막으로 언제 업데이트되었나? 현재 처리방침의 데이터 카테고리, 목적, 공유와 일치하는가?
3. **제품 내 동의 플로우.** 사용자가 데이터 사용 선택을 하는 실제 화면 (온보딩 동의, 설정 토글, "처리방침을 업데이트했습니다" 대화상자). 처리방침은 무엇을 하는지 말함; 동의 플로우는 사용자가 동의한 것을 말함. 일치해야 함.
4. **분야별 고지.** GLBA 개인정보 고지, HIPAA NPP, FERPA 디렉토리 고지, COPPA 직접 고지. 이들은 자체의 업데이트 의무와 일반 개인정보 처리방침과의 자체 일관성 요구사항이 있음. (아래 "분야별 고지" 참조.)

**각 표면의 위치 및 마지막 업데이트 날짜에 대한 필드를 practice profile에 추가.** 스윕은 각각을 현재 처리방침과 비교하고 차이를 표시: "개인정보 처리방침이 [date]에 업데이트됨. App Store 라벨이 [earlier date]에 마지막 업데이트됨 — 새 데이터 카테고리를 반영하지 않을 수 있음. CMP가 [date]에 마지막으로 설정됨 — 쿠키 목적이 처리방침과 일치하는지 확인."

깨끗한 개인정보 처리방침과 오래된 App Store 라벨을 가진 회사는 FTC 항의가 발생할 회사. 문서뿐 아니라 표면을 스윕할 것.

### 분야별 고지는 이 스윕의 범위에 포함됨

웹사이트 개인정보 처리방침은 하나의 고지. 연방 규제 관행은 웹사이트 처리방침이 대체하지 않는 별도의 분야별 고지를 요구. `## Regulatory footprint`에 다음 중 어느 것이 포함된 경우, 스윕은 웹사이트 처리방침에 추가로 해당 고지와도 실무를 비교 — 또는 그러한 고지가 설정되지 않은 경우 그 부재를 표시:

| Footprint 항목 | 비교할 분야별 고지 | 표시할 사항 |
|---|---|---|
| **GLBA / Reg P** (NPI를 처리하는 금융 기관) | GLBA 초기 + 연례 고지 (12 C.F.R. Part 1016, 또는 기능적 규제기관의 동등 규정) | 새로운 NPI 카테고리, 비계열 제3자와의 공유, 또는 Reg P 고지가 반영하지 않는 옵트아웃 메커니즘 변경을 암시하는 산출물. NPI를 받는 분석 벤더와 일치하는 Reg P 고지 업데이트 없이 DPA가 체결된 것은 갭. |
| **HIPAA** (covered entity 또는 BA) | Notice of Privacy Practices (45 C.F.R. § 164.520) | 새로운 사용 또는 공개, 새로운 일상 카테고리, 또는 환자 권리 메커니즘 변경을 암시하는 산출물. PHI를 흐르게 하는 새 하청업체와 일치하는 NPP 갱신 없이 BAA가 체결된 것은 갭. |
| **FERPA** (학교 또는 학교 서비스 제공자) | 연례 디렉토리 정보 / 권리 고지 (34 C.F.R. § 99.37) | 학교 관리자 예외 하에 서비스 제공자에 대한 새 공개 카테고리, 새 디렉토리 정보 요소, 또는 부모 동의 흐름에 영향을 미치는 변경을 암시하는 산출물. |
| **COPPA** (13세 미만 아동 대상 서비스 운영자) | 부모에 대한 직접 고지 + 온라인 고지 (16 C.F.R. § 312.4) | 아동으로부터 수집된 새 데이터 카테고리, 새 제3자 공개, 또는 검증 가능한 부모 동의 (VPC) 메커니즘 변경을 암시하는 산출물. |
| **VPPA / CPNI / DPPA / 기타 분야별** | 해당 법제의 특정 고지 또는 동의 체계 | 설정된 고지에 반영되지 않은 법제가 제한하는 처리 활동. |

**Footprint 내 법제에 대해 분야별 고지가 설정되지 않은 경우**, 일회성 발견이 아니라 모든 스윕에서 standing gap으로 표면화. 스윕 출력에 포함:

> **분야별 고지 커버리지:**
> - [regime]: [설정된 고지 경로 + 마지막 업데이트, 또는 "NOT CONFIGURED — flag each sweep until resolved"]

**스윕이 분야별 고지를 찾을 수 없는 경우**, 명시적으로 그렇게 말함 — 웹사이트 처리방침에 대해서만 차이를 조용히 기본값으로 적용하지 말 것. GLBA를 무시한 policy-monitor 스윕에 의존하는 핀테크 DPO는 구식 규제기관 대상 고지로 출시하고 경고가 없을 것. 갭을 큰 소리로 표면화.

**Footprint가 모호한 경우 사용자에게 질문.** `## Regulatory footprint`가 "GDPR / CCPA"라고 하지만 outputs 스캔이 PHI, NPI 또는 학생 데이터 카테고리를 표면화하는 경우, 진행하기 전에 footprint-vs-practice 불일치를 표면화: "Footprint에 [GLBA / HIPAA / FERPA / COPPA]가 나열되지 않았지만 이 스윕은 [category]를 포함하는 산출물을 보고 있습니다. 이 법제를 footprint에 추가해야 하며, 비교할 분야별 고지가 있습니까?"

---

## 모드 감지

**스윕 모드:** 인수 없음, `--sweep`, 또는 스케줄에 의해 트리거됨.
→ outputs 폴더를 스캔. 마지막 스윕 이후 모든 산출물을 현재 처리방침과 비교.

**직접 질의 모드:** 사용자가 제안된 새 관행에 대한 설명을 제공.
→ 그 관행을 현재 처리방침과 비교. 업데이트 제안.

---

## 모드 1: 스윕

### 범위 결정

`## Outputs` → **Last policy sweep** 날짜 읽기. outputs 폴더에서 그 날짜 이후 날짜의 출력 파일 스캔. 날짜가 기록되지 않은 경우 모든 파일을 스캔하고 메모: "First sweep — scanning all outputs."

outputs 폴더가 비어 있거나 마지막 스윕 이후 새 파일이 없는 경우:
> "[last sweep date] 이후 새 산출물이 없습니다. 처리방침이 최근 관행과
> 일치하는 것으로 보입니다. 다음 예정된 스윕: [date]."

스윕 완료 후 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 **Last policy sweep**을 오늘 날짜로 업데이트.

### 각 산출물 유형에서 읽을 사항

**PIA (개인정보 영향평가):**
- 추출: 처리된 데이터 카테고리, 목적, 관련된 제3자 / 재위탁자, 보유기간, 사용자 권리 함의, 처리에 부과된 모든 조건
- 표시: 해당 목록에 있지만 현재 개인정보 처리방침 약속에 없는 모든 것

**DPA 검토 (서명되거나 승인된):**
- 추출: 추가된 재위탁자, 합의된 데이터 위치, 다루어진 처리 목적, DPA 조건에 의해 생성된 정보주체에 대한 모든 의무
- 표시: 처리방침에 나열되지 않은 재위탁자(처리방침이 그들의 이름을 기재하는 경우), 새 처리 카테고리, 새 데이터 위치, 처리방침과 일치하지 않는 의무

**트리아지 결과 (PIA REQUIRED / PROCEED 결과):**
- 추출: 무엇이 승인되었는지, 공개 약속을 함의하는 모든 부과된 조건 (예: "출시 전에 영향을 받는 당사자에 대한 공개 필요")
- 표시: 처리방침이 다루지 않는 승인된 관행, 처리방침 문구가 필요한 조건

**DSAR 응답:**
- 추출: 이전 DSAR 응답에 없었던 새로 표면화된 데이터 카테고리, 시스템 목록에 추가된 모든 시스템
- 표시: 수집되었지만 처리방침에 명시되지 않은 데이터 카테고리

### 갭 식별

표시된 각 항목에 대해 평가:

**REQUIRED 업데이트** — 처리방침이 이 산출물과 모순되는 약속을 하거나, 처리가 발생 중이고 처리방침에 전혀 커버리지가 없음. 업데이트하지 않으면 중대한 허위 표시가 발생.

> 예: 처리방침이 "이름, 이메일, 결제 정보 수집"이라고 함. PIA가 위치
> 데이터 수집을 승인. 처리방침은 위치에 대해 아무 말도 하지 않음. 그것이
> REQUIRED 업데이트 — 공개하지 않은 데이터를 수집 중.

**ADVISABLE 업데이트** — 처리방침은 침묵하지만 충돌하지 않음. 업데이트 없이 처리가 방어 가능하지만, 업데이트하면 더 깨끗함.

> 예: 처리방침이 "서비스 제공자와 데이터를 공유할 수 있음"이라고 함. 새
> 분석 벤더와 DPA가 체결됨. 처리방침은 벤더의 이름을 기재하지 않지만
> 배제하지도 않음. 명명된 재위탁자 목록이 유지되는 경우 추가하는 것이
> 좋음.

### 스윕 출력 형식

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs — differs by role; see `## Who's using this`]

# Privacy Policy Monitor — Sweep Report

**Date:** [date]
**Outputs scanned:** [N files] | **New since last sweep:** [N files]
**Gaps found:** [N] REQUIRED | [N] ADVISABLE

---

## REQUIRED updates

### [Gap 1 short name]

**Source:** [filename / output type that triggered this]
**What's happening:** [plain description of the new practice]
**Current policy:** [quote the relevant section — or "No coverage"]
**Gap:** [what's missing or inconsistent]

**Suggested language:**
> *Add to [section name]:*
> "[Drafted policy text — specific, consistent with house style of the actual policy]"

---

[repeat for each REQUIRED gap]

---

## ADVISABLE updates

### [Gap name]

**Source:** [filename]
**What's happening:** [description]
**Current policy:** [quote or "Silent"]
**Suggested language:**
> *Add to / update [section]:*
> "[Drafted text]"

---

## No action needed

[List outputs scanned where no gaps were found — confirms they were reviewed]

---

## Next steps

- [ ] Review REQUIRED updates — each needs a decision before the associated
  feature/processing goes live (or immediately if already live)
- [ ] Review ADVISABLE updates — lower urgency but worth addressing at next
  policy refresh
- [ ] Next scheduled sweep: [date]
```

---

## 모드 2: 직접 질의

### 제안된 관행 파싱

사용자의 설명에서 추출:
- 어떤 데이터가 수집되거나 처리되고 있는가?
- 목적은 무엇인가?
- 누가 또 관련되어 있는가 (벤더, 파트너, 제3자)?
- 정보주체는 누구인가?
- 자동화된 의사결정이 있는가?
- 정보주체에 대한 새로운 공개가 필요한가?

설명이 모호한 경우, 진행하기 전에 명확화 질문 하나를 함. 긴 인테이크를 실행하지 말 것 — 이 모드는 빨라야 함.

### 처리방침 차이

현재 처리방침의 모든 관련 섹션에 대해 제안된 관행을 확인:

| Check | Current policy says | Proposed practice | Verdict |
|---|---|---|---|
| Data categories | [what policy lists] | [new category if any] | 🟢 Covered / 🟡 Gap / 🔴 Conflict |
| Purposes | [stated purposes] | [new purpose] | |
| Third parties / subprocessors | [stated parties] | [new party if any] | |
| Retention | [retention commitment] | [implied retention] | |
| User rights | [rights offered] | [any new rights implications] | |
| Disclosure / notice | [what policy says about telling users] | [what this practice requires] | |

### 직접 질의 출력 형식

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs — differs by role; see `## Who's using this`]

# Privacy Policy Check: [Proposed practice in one line]

**Bottom line:** [POLICY UPDATE REQUIRED / ADVISABLE / NO UPDATE NEEDED]

---

## What's covered

[List aspects of the proposed practice already addressed by the current policy —
brief, confirms they don't need to change]

## What's missing

### [Gap 1]

**Current policy:** [quote or "Silent"]
**What's needed:** [why this gap matters — legal, reputational, or consistency reason]

**Suggested language:**
> *Add to [section]:*
> "[Drafted text]"

### [Gap 2]
[same format]

## What conflicts

### [Conflict 1 — if any]

**Current policy says:** [quote]
**Proposed practice does:** [what conflicts]
**Resolution:** [which one needs to change and why — usually the practice adjusts
to match the policy, or the policy gets updated to a defensible new position]

---

## Timing

[If any gap is REQUIRED: "Policy update should happen before this goes live."
If ADVISABLE: "Can proceed; update at next policy refresh."]
```

---

## 제안 문구 품질 기준

처리방침 문구는 다음과 같아야 함:
- 기존 처리방침의 어조와 스타일에 일치 (초안 작성 전에 설정 CLAUDE.md
  요약뿐만 아니라 실제 문서를 읽을 것)
- 의미 있을 만큼 구체적이지만 일상적인 변경이 깨뜨리지 않을 만큼 구체적이지
  않아야 함 ("우리 사업 운영을 지원하는 서비스 제공자"가 모든 벤더의
  이름을 기재하는 것보다 더 오래 견딤)
- 팀이 지킬 수 없는 약속을 하지 않을 것 (예: 아키텍처가 해당 데이터를
  분석 벤더로 흐르게 하는 경우 "위치 데이터를 절대 공유하지 않음"이라고
  초안 작성하지 말 것)
- 문장 추가뿐만 아니라 더 넓은 처리방침 입장 변경이 필요할 수 있는 곳을
  표시

초안 작성 시 항상 어느 섹션에 추가할지 명시. 적절한 섹션이 없는 경우, 그렇게 말하고 만들 것을 제안.

---

## 스케줄 통합

`/privacy-legal:policy-monitor`를 주간으로 실행하기 위해 본인의 스케줄러(캘린더, 작업 관리자, 또는 CI)에 정기 알림 설정. 예약 실행에는 이 플러그인에 번들되지 않은 예약 작업 통합이 필요.

스윕이 실행될 때마다 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 `## Outputs` → **Last policy sweep**을 업데이트하므로, 다음 스윕은 새 파일만 봄.

---

## 다음 단계 결정 트리로 마무리

CLAUDE.md `## Outputs`에 따라 다음 단계 결정 트리로 종료. 이 스킬이 방금 생성한 것에 옵션을 맞춤화 — 5개의 기본 분기(X를 작성, 상부 보고, 더 많은 사실 수집, 관망, 다른 것)는 시작점이지 고정된 것이 아님. 트리가 산출물; 변호사가 선택.

스윕이 ~10개 이상의 드리프트 발견사항을 표면화한 경우, 또는 사용자가 요청할 때마다: 대시보드를 제공 (CLAUDE.md `## Outputs → Dashboard offer for data-heavy outputs` 참조). 이 산출물에 맞게 제안 형태 조정 — 표면별 카운트(policy clause / PIA / DPA / triage), 심각도별 카운트, 출처 아티팩트와 권장 시정 조치가 있는 정렬 가능한 발견사항 그리드.

## 이 스킬이 하지 않는 것

- 처리방침 자체를 업데이트하지 않음 — 제안 문구를 초안 작성하고 결정을
  표시하지만, 사람이 모든 변경을 검토하고 승인.
- 규제 변경을 잡지 않음 — 그것은 `reg-gap-analysis`. 이 스킬은 외부 법적
  변경이 아니라 내부 실무 드리프트를 모니터링.
- 산출물이 저장되도록 강제하지 않음 — 팀이 설정된 폴더에 PIA를 저장하지
  않으면 스윕이 찾지 못함. 직접 질의 모드는 저장된 산출물 없이 작동.
- 비공식 결정에 대한 이메일이나 Slack을 읽지 않음 — 설정된 폴더에 저장된
  구조화된 산출물만.
