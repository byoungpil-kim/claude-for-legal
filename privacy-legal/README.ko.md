# 프라이버시 자문 플러그인 (Privacy Counsel Plugin)

사내 프라이버시 자문 워크플로우: DPA 검토, DSAR 응답 초안, PIA 생성, 규정-정책 갭 분석. 실제 개인정보 처리방침, DPA 템플릿, 참고 PIA로부터 학습한 팀 실무 프로필을 중심으로 구축되었습니다.

**모든 산출물은 변호사 검토를 위한 초안입니다 — 출처가 표기되고, 플래그되고, 게이트되어 있습니다 — 법적 결론이 아닙니다.** 플러그인은 작업을 합니다: 문서를 읽고, 협상 지침을 적용하고, 이슈를 찾고, 메모 초안을 작성합니다. 변호사가 검토하고, 검증하고, 결정합니다. 인용은 출처별로 태그되어 어떤 것이 연구 도구에서 왔고 어떤 것이 확인이 필요한지 알 수 있습니다. 특권 마커는 보수적으로 적용되어 우연히 포기되는 일이 없도록 합니다. 결과적 행동 — 제출, 발송, 실행 — 은 명시적 확인 뒤에 게이트되어 있습니다.

## 대상 사용자

| 역할 | 주요 워크플로우 |
|---|---|
| **프라이버시 자문 변호사(Privacy counsel)** | DPA 검토, PIA 승인, 규제 갭 분석 |
| **프라이버시 프로그램 매니저** | DSAR 처리, PIA 인테이크, 벤더 프라이버시 검토 |
| **제품 자문 변호사(Product counsel)** | 출시용 PIA 생성 |
| **고객지원(Support / CS)** | DSAR 1차 응답 (상부 보고 포함) |

## 첫 실행: cold-start 인터뷰

플러그인은 다음을 학습하기 위해 인터뷰를 진행합니다: 당신이 컨트롤러인지 프로세서인지, 어떤 규제가 실제로 적용되는지, DPA에서 무엇에 동의하고 무엇에 동의하지 않을 것인지. 그런 다음 세 가지 시드 문서 — 본인의 개인정보 처리방침, DPA 템플릿, 만족스러운 PIA 하나 — 를 읽고 실제 입장과 자체 양식을 학습합니다.

구성은 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`에 저장되며 플러그인 업데이트 후에도 유지됩니다.

```
/privacy-legal:cold-start-interview
```

## 명령어 (Commands)

| 명령어 | 기능 |
|---|---|
| `/privacy-legal:cold-start-interview` | Cold-start 인터뷰 |
| `/privacy-legal:use-case-triage [activity]` | PIA가 필요한가? 빠른 분류 + 조건 |
| `/privacy-legal:dpa-review [file]` | 협상 지침에 대조하여 DPA 검토 (방향 자동 감지) |
| `/privacy-legal:dsar-response` | DSAR을 단계별로 진행하며 응답 초안 작성 |
| `/privacy-legal:pia-generation [feature]` | 자체 양식으로 PIA 생성 |
| `/privacy-legal:reg-gap-analysis [regulation]` | 신규 규정을 현재 정책/실무와 비교 |
| `/privacy-legal:policy-monitor` | 주간 정책 드리프트 스윕, 또는 제안된 새 실무에 대한 직접 질의 |
| `/privacy-legal:matter-workspace` | 사건 워크스페이스 관리 (다중 의뢰인 개인 변호사 전용) — new, list, switch, close, none |

## 스킬 (Skills)

| 스킬 | 목적 |
|---|---|
| **cold-start-interview** | 인터뷰와 시드 문서로부터 CLAUDE.md 작성 |
| **use-case-triage** | PIA / DPIA가 필요한가, 진행해도 되는가? 정책 충돌 점검 + 핸드오프 |
| **dpa-review** | 양방향(프로세서/컨트롤러) DPA 조항별 검토 |
| **dsar-response** | 본인 확인 → 시스템 점검 → 면제 → 응답 초안 |
| **pia-generation** | 정책 일관성 점검과 함께 자체 양식 PIA |
| **reg-gap-analysis** | 신규 규정 vs. 현재 상태, 개선 계획 |
| **policy-monitor** | 실무 드리프트를 위해 산출물 크롤; 정책 문구 업데이트 초안 작성 |
| **matter-workspace** | 다중 의뢰인 실무를 위한 사건 워크스페이스 생성, 목록, 전환, 종료; 각 의뢰인/사건을 격리하여 컨텍스트가 새지 않도록 함 |

## 빠른 시작 (Quick start)

### 1. 설정

```
/privacy-legal:cold-start-interview
```

준비해야 할 것: 공개 개인정보 처리방침 URL, 표준 DPA, 참고 PIA 하나.

### 2. 새 기능 또는 처리 활동 트리아지

```
/privacy-legal:use-case-triage "Marketing wants to use behavioral data for ad personalization"
```

산출물: PROCEED / PIA REQUIRED / DPIA MANDATORY / STOP — 조건 표, 적법 처리근거
질문, 그리고 같은 대화에서 PIA를 시작할지 제안.

### 3. 고객사 DPA 검토

```
/privacy-legal:dpa-review customer-dpa.pdf
```

산출물: 방향 자동 감지, 협상 지침 대비 조항별, 제안된 레드라인, 정책 일관성 점검.

### 4. DSAR 처리

```
/privacy-legal:dsar-response
```

다음을 단계별로 진행: 분류 → 확인 → 위치 파악 → 면제 → 초안. config CLAUDE.md의 시스템 목록을 사용합니다.

### 5. 새 기능에 대한 PIA

```
/privacy-legal:pia-generation "Location sharing feature"
```

인테이크 질문 → 자체 양식 PIA → 정책 차이 비교 → 조건 목록.

## 어떻게 학습하는가

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 실무 프로필은 정적이지 않습니다 — 플러그인을 사용함에 따라 개선됩니다. 스킬은 산출물이 조정해야 할 기본값을 사용했을 때 알려줍니다. `policy-monitor` 스킬은 정책과 실무 사이의 드리프트를 감시하고 업데이트를 제안합니다. 설정을 다시 실행하거나, 파일을 직접 편집하거나, 스킬에 새 입장을 기록하도록 지시할 수 있습니다.

## 파일 구조

```
privacy-legal/
├── .claude-plugin/plugin.json
├── .mcp.json
├── CLAUDE.md
├── README.md
├── skills/
│   ├── cold-start-interview/
│   ├── use-case-triage/
│   ├── dpa-review/
│   ├── dsar-response/
│   ├── pia-generation/
│   ├── reg-gap-analysis/
│   ├── policy-monitor/
│   └── matter-workspace/
└── hooks/hooks.json
```

## 참고 사항 (Notes)

- DPA 검토는 양방향입니다: 같은 스킬이 고객사 DPA(운영 유연성 방어)와 벤더 DPA(데이터 보호)를 모두 처리합니다. 방향은 자동 감지되거나 물어봅니다.
- PIA 형식은 시드 PIA에서 옵니다. 설정 시 제공하지 않았다면 일반 구조를 사용합니다 — 참고 PIA와 함께 설정을 다시 실행하여 고치세요.
- 갭 분석(`reg-gap-analysis`)은 들어오는 규정을 처리합니다. Policy monitor는 내부 실무 드리프트를 처리합니다. 변화 방향에 따라 다른 도구입니다.
- Policy monitor는 스윕이 작동하려면 산출물 폴더가 구성되어 있어야 합니다(설정 중 설정). 직접 질의 모드는 그것 없이도 작동합니다.
