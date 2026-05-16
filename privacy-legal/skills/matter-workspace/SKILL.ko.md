---
name: matter-workspace
description: >
  사건 워크스페이스(matter workspace)를 관리합니다 — 생성, 목록 조회, 전환, 종료, 또는 분리(실무 단위).
  여러 의뢰인을 다루는 실무자를 위해 한 의뢰인 또는 한 수임 건의 컨텍스트를 다른 모든 것과
  분리시켜 유지합니다. 사용자가 새로운 사건을 열거나, 사건을 전환하거나, 사건 목록을 조회하거나,
  사건을 종료/보관하거나, 실무 단위에서만 작업하고자 할 때 사용하세요.
argument-hint: "<new | list | switch | close | none> [slug]"
---

# /matter-workspace

실무자는 여러 의뢰인과 여러 사건에 걸쳐 일합니다. 사건 워크스페이스(matter workspace)는 한 의뢰인 또는 한 수임 건의 컨텍스트를 다른 모든 것과 분리시켜 유지합니다. 이 스킬은 그러한 워크스페이스를 관리합니다.

## 서브커맨드

- `/privacy-legal:matter-workspace new <slug>` — 새 사건 워크스페이스를 생성하고, 짧은 인테이크(intake)를 실행하며, `matter.md`를 작성합니다
- `/privacy-legal:matter-workspace list` — 상태 및 활성 플래그와 함께 사건들을 나열합니다
- `/privacy-legal:matter-workspace switch <slug>` — 활성 사건을 설정합니다
- `/privacy-legal:matter-workspace close <slug>` — 사건을 보관합니다 (`~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/_archived/`로 이동, 절대 삭제하지 않음)
- `/privacy-legal:matter-workspace none` — 모든 활성 사건으로부터 분리하여, 실무 단위에서만 작업합니다

## 지침

1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`를 읽습니다 — `## Matter workspaces` 섹션이 채워져 있는지 확인합니다. `Enabled`가 `✗`라면, 사용자에게 다음과 같이 알립니다: "사건 워크스페이스가 꺼져 있습니다 — 사내(in-house) 실무로 한 명의 의뢰인을 가진 상태로 구성되어 있어, 플러그인은 자동으로 실무 단위 컨텍스트에서 작업합니다. 실제로 여러 의뢰인에 걸쳐 일하신다면, `/privacy-legal:cold-start-interview --redo`를 다시 실행하시고 사설 실무(private-practice) 환경을 선택하세요. 그렇지 않다면, `/matter-workspace`는 전혀 필요하지 않습니다." 오류를 내지 마세요 — 비활성화 상태는 사내 사용자에게 예상되는 상태입니다.
2. 아래 서브커맨드 로직을 사용합니다.
3. `$ARGUMENTS`의 첫 번째 토큰으로 분기합니다:
   - `new` → 인테이크 인터뷰를 실행하고, `~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/<slug>/matter.md`를 작성하며, `history.md`와 `notes.md`를 시드합니다.
   - `list` → `~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/*/matter.md`를 열거하고, 표를 출력하며, 활성 사건을 표시합니다.
   - `switch` → 실무 단위 CLAUDE.md의 `Active matter:` 라인을 업데이트합니다.
   - `close` → `~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/<slug>/`를 `~/.claude/plugins/config/claude-for-legal/privacy-legal/matters/_archived/<slug>/`로 이동하고, `history.md`에 종료 날짜를 기록합니다.
   - `none` → `Active matter:`를 `none — practice-level context only`로 설정합니다.
4. 사용자에게 변경된 내용을 보여주고 기록 전에 확인합니다.

## 참고

- 이 스킬은 실무 단위 CLAUDE.md에서 `Cross-matter context`가 `on`이 아닌 한, 여러 사건에 걸쳐서 읽지 않습니다.
- 보관(archiving)은 삭제가 아닙니다 — 종료된 사건은 보유/이해상충 목적으로 읽을 수 있게 남아 있습니다.
- 슬러그(slug)는 하이픈으로 연결된 소문자입니다. 보관된 것과 활성 것에 슬러그가 재사용되는 경우, 보관된 것은 `_archived/<slug>/` 아래에 보존됩니다.

---

# 사건 워크스페이스 (Matter Workspace)

다(多)의뢰인 실무자(사설 실무 — 단독, 소형 펌, 대형 펌)는 많은 사건에 걸쳐 일합니다. 한 사건의 컨텍스트가 다른 사건으로 누출되면 안 됩니다. 이 스킬은 그것을 실현시키는 얇은 파일 관리 레이어입니다.

**기본 상태는 꺼짐(off)입니다.** 사내(in-house) 사용자는 이를 절대 보지 않습니다 — 그들은 실무 단위에서만 실행됩니다. 사건 워크스페이스는 사설 실무 사용자에 대해 콜드스타트에서 켜지거나, 실무 단위 CLAUDE.md의 `## Matter workspaces`를 편집하여 켜집니다. `Enabled`가 `✗`라면, 이 스킬은 실행되지 않습니다; 위의 워크플로는 비활성화 상태를 설명하고 실제로 사건 격리가 필요한 사용자에게 `/privacy-legal:cold-start-interview --redo`를 제안합니다.

## 저장소 레이아웃

모든 사건 데이터는 다음 아래에 저장됩니다:

```
~/.claude/plugins/config/claude-for-legal/privacy-legal/
├── CLAUDE.md                       # 실무 단위 실무 프로필
└── matters/
    ├── <slug>/
    │   ├── matter.md               # 의뢰인, 상대방, 사건 유형, 주요 사실, 오버라이드
    │   ├── history.md              # 사건, 결정, 초안, 검토의 일자별 로그
    │   ├── notes.md                # 자유 형식의 작업 노트
    │   └── outputs/                # 이 사건에 대한 스킬 산출물 (선택적 서브폴더)
    └── _archived/
        └── <slug>/                 # 종료된 사건들 — 읽을 수 있으나 활성 아님
```

슬러그는 하이픈으로 연결된 소문자입니다. 예시: `acme-msa-2026`, `zenith-renewal`, `vendor-xyz-nda`.

## 활성 사건은 실무 CLAUDE.md에 있습니다

실무 단위 CLAUDE.md의 `## Matter workspaces` 아래의 `Active matter:` 라인이 유일한 진실의 원천(single source of truth)입니다. 사건 전환은 그 라인을 편집하는 것입니다. 별도의 상태 파일은 없습니다.

## 서브커맨드 로직

### `new <slug>`

1. 슬러그가 `matters/<slug>/` 또는 `matters/_archived/<slug>/`에 이미 존재하지 않는지 확인합니다. 재사용되는 경우 사용자에게 다른 슬러그를 선택하도록 요청합니다.
2. 인테이크 인터뷰를 실행합니다:
   - **의뢰인 (Client)** (우리가 대리하는 당사자, 또는 사내라면 내부 사업부)
   - **상대방 (Counterparty)** (반대편 — 여럿일 수 있음)
   - **사건 유형 (Matter type)** (전형적인 카테고리에 대해 플러그인의 실무 프로필을 읽으세요; privacy-legal의 경우: PIA (처리 활동) | DPA 검토 | DSAR | 규제기관 문의 | 이전 메커니즘 검토 | 사고 | 기타)
   - **기밀성 수준 (Confidentiality level)** (standard | heightened | clean-team — heightened는 여러 사건이 공유되는 환경에서 추가적 주의를 환기시킴)
   - **주요 사실 (Key facts)** (2-5문장: 이 사건이 무엇에 관한 것인지, 이해관계자가 누구인지, 무엇이 걸려 있는지)
   - **이 사건에 한정된 실무 플레이북 오버라이드** (예: "의뢰인이 12개월이 아닌 24개월 LoL cap을 요구함", "상대방은 전략적 파트너 — 관계 보존적 톤")
   - **관련 사건 (Related matters)** (연결된 사건의 슬러그)
3. 아래 템플릿을 사용해 `matters/<slug>/matter.md`를 작성합니다.
4. `matters/<slug>/history.md`를 단일 "Opened" 항목으로 시드합니다.
5. 빈 `matters/<slug>/notes.md`를 만듭니다.
6. **자동으로** 새 사건으로 전환하지 **마세요**. "지금 `<slug>`로 전환하시겠습니까? (`/privacy-legal:matter-workspace switch <slug>`)"라고 물어보세요.

### `list`

`matters/*/matter.md`를 열거합니다. 각 파일의 프론트매터(front-matter) 또는 첫 몇 줄을 읽어 상태를 추출합니다. 표를 출력합니다:

| Slug | Client | Matter type | Status | Opened | Active |
|---|---|---|---|---|---|

현재 활성 사건을 `*`로 표시합니다. `_archived/*`가 존재한다면 별도의 "Archived" 제목 아래에 포함합니다.

### `switch <slug>`

1. `matters/<slug>/matter.md`가 존재하는지 확인합니다. 존재하지 않으면 `/privacy-legal:matter-workspace new <slug>`를 제안합니다.
2. 실무 단위 CLAUDE.md의 `Active matter:` 라인을 `Active matter: <slug>`로 편집합니다.
3. 사용자에게 matter.md 요약을 보여 올바른 사건에 있는지 확인할 수 있도록 합니다.

### `close <slug>`

1. `matters/<slug>/`가 존재하는지 확인합니다.
2. `matters/<slug>/history.md`에 오늘 날짜로 "Closed" 항목을 추가합니다.
3. `matters/<slug>/` → `matters/_archived/<slug>/`로 이동합니다.
4. 종료된 사건이 활성 사건이었다면, `Active matter:`를 `none — practice-level context only`로 설정합니다.

### `none`

실무 단위 CLAUDE.md의 `Active matter:`를 `none — practice-level context only`로 설정합니다. 사용자와 함께 확인합니다.

## `matter.md` 템플릿

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs — differs by role; see `## Who's using this` in the practice-level CLAUDE.md]

# Matter: [Client] — [short description]

**Slug:** [slug]
**Opened:** [YYYY-MM-DD]
**Status:** active
**Confidentiality:** [standard / heightened / clean-team]

---

## Parties

**Client:** [name]
**Counterparty:** [name(s)]

## Matter type

[vendor MSA | customer agreement | NDA | SaaS subscription | amendment | renewal | other — with one-line rationale]

## Key facts

[2–5 sentences. What this matter is about. Who the stakeholders are. What's at stake. What makes it different from the default playbook.]

## Matter-specific overrides

*Any deviation from the practice-level playbook that applies to this matter and only this matter.*

- [e.g., "LoL cap: client requires 24 months, not house standard 12."]
- [e.g., "Tone: relationship-preserving — counterparty is a strategic partner."]
- [e.g., "Governing law: must be English law, not Delaware."]

## Related matters

- [slug — one line why related]

## Notes on confidentiality

[If heightened or clean-team, describe why. Who may see matter files. Whether cross-matter context is permissible even if globally on.]
```

## `history.md` 시드

```markdown
# History: [Client] — [short description]

Append-only event log. Most recent at top.

---

## [YYYY-MM-DD] — Matter opened

Intake completed. Slug: `[slug]`. Status: active.
[Any initial context worth preserving beyond matter.md — e.g., "Opened in response to inbound MSA draft from [counterparty]."]
```

## 사건 간 컨텍스트 (Cross-matter context)

실무 단위 CLAUDE.md에는 `Cross-matter context:` 플래그가 있습니다. 이 값이 `off`일 때(기본값), 사건 A에서 작업하는 스킬은 다른 어떤 `B`에 대해서도 `matters/B/`의 파일을 **절대 읽지 않습니다**. 끝입니다. 이것이 이 설정이 제공하기 위해 존재하는 기밀성 보장입니다.

이 값이 `on`일 때, 스킬은 사용자가 명시적으로 요청하는 경우에만(예: "지난 5건의 벤더 사건에서 책임 한도(LoL caps)에 대한 우리의 입장을 비교해줘") 사건 폴더에 걸쳐 파일을 읽을 수 있습니다. `on`일 때조차, 기본값은 사용자가 사건 간 뷰를 요청하지 않는 한 활성 사건만 로드하는 것입니다.

## 이 스킬이 하지 않는 것

- **이해상충 확인(conflicts check) 실행.** 이해상충은 실무자/펌의 일입니다; 인테이크는 사용자가 선언하는 내용을 수집합니다.
- **보유(retention) 강제.** 종료는 사건을 보관하는 것이지, 삭제하지 않습니다. 보유 정책은 범위 밖입니다.
- **산출물 자동 라우팅.** 실질적인 스킬이 어디에 쓸지 결정합니다; 이 스킬은 *어느 폴더가* 활성인지를 그 스킬에 알려주지, 그 안에 무엇을 넣을지는 알려주지 않습니다.
- **사건 간이 적절한지 판단.** 플래그를 읽고 따릅니다.
