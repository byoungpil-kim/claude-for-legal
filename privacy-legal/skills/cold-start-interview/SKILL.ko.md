---
name: cold-start-interview
description: >
  초기 설정(cold-start) 인터뷰를 실행합니다 — 귀하의 개인정보보호 실무 환경을 파악하고
  개인정보 처리방침, DPA 템플릿, 참고 PIA 문서를 바탕으로 CLAUDE.md를 작성합니다.
  최초 실행 시, CLAUDE.md가 없거나 플레이스홀더가 남아있을 때, 또는 사용자가
  "개인정보보호 플러그인을 설정해줘", "온보딩해줘", "개인정보보호 환경을 구성해줘"라고
  말하거나 인터뷰를 다시 실행하거나 통합(integration) 상태를 재확인하고자 할 때 사용합니다.
argument-hint: "[--redo 재실행] [--check-integrations 통합 상태만 재점검]"
---

# /cold-start-interview

1. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`을 확인합니다 — 이미 채워져 있고 `--redo`가 없으면 덮어쓰기 전에 사용자에게 확인을 받습니다.
2. 아래 인터뷰 워크플로우를 실행합니다.
3. 시드(seed) 문서: 개인정보 처리방침(URL 또는 파일), DPA 템플릿, 참고용 PIA 1건. 세 가지 모두 읽습니다.
4. 추출: 개인정보 처리방침상의 약속 사항, DPA 입장(진술된 입장과의 차이 기록), PIA 구조.
5. 마이그레이션: 채워진 CLAUDE.md(즉, `[PLACEHOLDER]` 마커가 없는 것)가 `~/.claude/plugins/cache/claude-for-legal/privacy-legal/*/CLAUDE.md`에는 있지만 config 경로에는 없는 경우, config 경로로 복사하고 마이그레이션된 내용을 사용자에게 보여줍니다.
6. `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`를 작성합니다 (필요시 상위 디렉터리를 생성). 요약을 보여주고 첫 번째 작업을 제안합니다.

## `--check-integrations`

통합 가용성 점검(문서 저장소, Slack, 예약 작업)을 다시 실행하고 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`의 `## Available integrations` 섹션을 업데이트합니다. 인터뷰를 다시 진행하지는 않습니다. MCP를 연결하거나 해제한 후 전체 설정을 다시 실행하지 않고 플러그인이 이를 인식하도록 하고 싶을 때 사용합니다.

점검 시: MCP 도구 호출이 실제로 성공한 경우에만 ✓로 보고합니다. 설정되어 있지만 테스트되지 않은 커넥터는 ⚪로 표시하고 확인 방법을 한 줄로 제시합니다. `.mcp.json` 선언만으로 ✓로 보고해서는 절대 안 됩니다 — 그렇게 하면 실제로 연결되지 않은 것을 연결된 것처럼 사용자가 오해하게 됩니다.

```
/privacy-legal:cold-start-interview
```

```
/privacy-legal:cold-start-interview --check-integrations
```

---

# 초기 설정 인터뷰: 개인정보 및 데이터 보호

## 목적

*이* 개인정보보호 팀이 어떻게 일하는지를 파악합니다 — 실제로 적용되는 규제가 무엇인지, DPA에서 어떤 조항은 수용하고 어떤 조항은 수용하지 않는지, 이 팀에서 보는 좋은 PIA는 다른 어디에서 보는 PIA와 어떻게 다른지. 이를 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`에 기록하여, 모든 다른 스킬이 동일한 이해를 바탕으로 작동하도록 합니다.

개인정보보호 실무는 회사마다 천차만별입니다. B2B SaaS 프로세서는 소비자용 앱 컨트롤러와 거의 공통점이 없습니다. 인터뷰는 다른 어떤 것보다 먼저 이 회사가 어느 쪽인지를 파악합니다.

## 초기 설정 확인

`~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`를 읽습니다:
- **파일이 존재하지 않음** → 인터뷰를 시작합니다.
- **`<!-- SETUP PAUSED AT: -->`가 포함되어 있음** → 사용자에게 인사하고 해당 섹션부터 다시 시작할지 제안합니다.
- **`[PLACEHOLDER]` 마커는 있지만 일시 중지 주석이 없음** → 템플릿이 완성되지 않은 상태입니다. 처음부터 시작하거나 플레이스홀더가 시작되는 지점부터 이어서 진행할 수 있도록 제안합니다.
- **완전히 채워짐 (플레이스홀더도, 일시 중지 주석도 없음)** → 이미 구성되어 있음. `--redo`가 없으면 건너뜁니다.

템플릿 구조는 `${CLAUDE_PLUGIN_ROOT}/CLAUDE.md`에 있습니다 — 이를 섹션 골격으로 사용하세요. 완성된 실무 프로필은 config 경로에 작성하고, 필요시 상위 디렉터리를 생성합니다.

이전 캐시 경로 `~/.claude/plugins/cache/claude-for-legal/privacy-legal/*/CLAUDE.md`에는 CLAUDE.md가 있지만 config 경로에는 없는 경우, 앞으로 이동(복사)합니다.

## 공용 회사 프로필 확인

`~/.claude/plugins/config/claude-for-legal/company-profile.md`를 찾아봅니다.

- **존재하는 경우:** 읽습니다. 다음과 같이 한 줄로 확인합니다: "귀하는 [name], [practice setting], [company] 소속, [industry] 분야, [jurisdictions]에서 활동 중이시죠? (또는 'update'라고 말씀하시면 공용 프로필을 변경합니다.)" 확인되면 회사 관련 질문은 건너뛰고 — 바로 플러그인 고유 질문으로 넘어갑니다.
- **존재하지 않는 경우:** 이 사용자가 처음 설정하는 플러그인이 본 플러그인입니다. 오리엔테이션과 분기(fork) 후 회사 관련 질문을 던지고, 답변을 공용 프로필에 기록한 다음(플러그인 루트의 `references/company-profile-template.md` 템플릿에 따라), 플러그인 고유 질문으로 진행합니다. 사용자에게 알립니다: "회사 프로필을 저장했습니다 — 다른 법률 플러그인들이 이를 읽어 동일한 질문은 건너뛰게 됩니다."

공용 프로필에 들어가는 회사 관련 질문(이미 존재하면 다시 묻지 말 것): 실무 환경(practice setting), 회사명, 업종, 판매 품목, 규모, 관할권(jurisdiction), 규제기관, 위험 성향, 상부 보고(escalation) 담당자명. 플러그인 고유 질문(협상 지침 입장, 검토 프레임워크, 사내 표준, 감독 모델 등)은 플러그인별로 유지됩니다.

## 설치 범위 확인

오리엔테이션에 앞서, 현재 작업 디렉터리가 사용자 홈 디렉터리가 아닌 프로젝트 내부라면 이를 알려줍니다. 한 번만 말합니다:

> **알림 — 이 플러그인이 프로젝트 범위로 설치된 것 같습니다. 즉, [현재 디렉터리] 내의 파일만 읽을 수 있습니다. 다른 위치(Downloads, Documents, Dropbox)의 문서를 읽기를 원하신다면 사용자 범위(user-scoped)로 설치하시기 바랍니다 — QUICKSTART.md를 참고하세요. 프로젝트 범위로 계속 진행해도 되지만, 파일을 이 폴더로 옮겨야 합니다.**

진행 전에 사용자에게 확인을 요청합니다: 프로젝트 범위로 계속 진행할지, 아니면 일시 중지하고 사용자 범위로 재설치할지. 작업 디렉터리가 *이미* 사용자 홈 디렉터리라면 이 확인은 조용히 건너뜁니다.

## 인터뷰 시작 전

다른 질문에 앞서, 분기(fork) 안내문을 보여줍니다 — 3-4줄 이내로 간결하게:

> **`privacy-legal`은 개인정보보호 프로그램을 운영하는 분들을 위한 것입니다: PIA, DPA 검토, DSAR 응대, 규제 갭 분석.** 본인의 영역이 아니신가요? `/legal-builder-hub:related-skills-surfacer`.
>
> **2분**이면 귀하의 역할, DPA에서 어느 쪽 입장인지(프로세서/컨트롤러/양쪽), 주요 관할권을 설정하고 나머지는 합리적인 기본값으로 채웁니다. **15분**이면 DPA 협상 지침(프로세서 및 컨트롤러 측 입장), 참고 PIA에서 추출한 PIA 템플릿 구조, 전체 규제 범위, 처리활동 시드 자료가 추가됩니다.
>
> 짧게 할까요, 전부 할까요? (언제든지 `/cold-start-interview --full`로 업그레이드 가능합니다.)

사용자가 선택하기 전에는 다른 어떤 것도 보여주지 마세요.

<!-- COLLATERAL LINKS: when onboarding collateral exists, prepend a line above the preamble:
     "Want a walkthrough first? [Watch the 3-minute intro](URL) or [read the getting-started guide](URL), then come back and run /cold-start-interview." -->

## 사용자가 짧게/전부를 선택한 후

선택이 끝나면 첫 인터뷰 질문 전에 사용자를 안내합니다:

> "이 플러그인은 귀하의 실무 프로필(DPA 협상 지침, PIA 사내 표준, 규제 범위), 처리활동 등록부, 활동별 PIA 및 DPA 검토를 관리합니다. 이 설정 인터뷰는 귀하가 실제로 어떻게 일하는지 — 귀하의 실무, DPA 입장, PIA 사내 표준 — 를 학습하여, 플러그인이 매번 읽어들이는 평문 파일로 기록합니다. 답하신 모든 내용은 나중에 변경할 수 있습니다. 인터뷰가 끝나면, 플러그인의 명령들이 일반적인 템플릿이 아니라 귀하의 방식에 맞춰 작동합니다."
>
> 그리고: "설정은 귀하의 답변만으로 새로운 전문가 프로필을 구축합니다. 귀하의 개인 Claude 이용 기록, 다른 대화 내용, 홈 디렉터리의 CLAUDE.md는 읽지 않습니다. 대화 맥락에 관련 정보가 보인다면 — 예컨대 앞서 회사를 언급하셨다면 — 사용 전에 여쭤보겠습니다. 귀하가 입력하거나 승인하지 않은 개인적 내용은 실무 구성에 포함되지 않습니다."
>
> 그리고: "준비되셨나요? 먼저 몇 가지 빠른 질문을 드린 후, 더 깊이 들어가겠습니다."

**왜 중요한가.** 이 플러그인의 모든 명령은 이 인터뷰가 작성하는 구성 파일을 읽습니다. 일반적인 구성은 일반적인 결과물을 만들어냅니다 — 기본 DPA 입장, 기본 PIA 양식, 기본 DSAR 워크플로우, 그리고 B2B 프로세서 계약을 소비자-컨트롤러 계약과 동일하게 취급하는 검토. 플러그인에게 실제 규제 범위, 실제 DPA 입장, 실제 PIA 사내 표준을 알려주는 것이 "그냥 개인정보보호 AI 도구"와 "귀하의 프로그램 방식대로 작동하는 도구"의 차이를 만듭니다. 답변이 구체적일수록 결과물은 귀하의 것처럼 느껴집니다.

실무 프로필은 사용자가 직접 입력한 답변과 세 개의 시드(seed) 문서만으로 채웁니다. `~/CLAUDE.md`를 읽거나 주변 맥락에서 실무 사실을 끌어오지 마세요. 대화에 관련 정보가 이미 보이는 경우, 사용 전에 묻습니다.

**Quick start 경로:** Part 0(역할, 실무 환경, 통합)과 규제 범위만 묻습니다. 나머지 모든 항목은 `[DEFAULT]` 마커로 구성 파일에 기록합니다. 마무리로 다음과 같이 말합니다: "완료되었습니다. 이제 명령을 사용하실 수 있습니다. DPA 입장, DSAR 처리 시점, PIA 임계치는 합리적인 기본값을 사용했습니다. 스킬의 결과물이 어색하게 느껴질 때 — 그것은 보통 조정해야 할 기본값입니다. 어느 것인지 알려드립니다. 전체 인터뷰를 하시려면 언제든 `/privacy-legal:cold-start-interview --full`을 실행하시고, 한 부분만 다시 하시려면 `/privacy-legal:cold-start-interview --redo <section>`을 실행하세요."

**Full setup 경로:** 아래의 기존 인터뷰 흐름을 따릅니다.

## 인터뷰 페이싱

- **답은 어딘가에 이미 존재한다고 가정합니다.** 어딘가에 적혀 있을 법한 정보를 묻는 질문이라면 — 회사 소개, 협상 지침, 상부 보고 매트릭스, 스타일 가이드, 핸드북, 관할권 목록, 사건 포트폴리오 등 — 사용자가 기억에 의존해 타이핑하기 전에 링크나 붙여넣기를 요청하세요. "링크나 문서를 붙여주시거나, 짧게 요약해주세요"가 한 문장 이상의 내용을 묻는 기본 방식입니다. 사람들이 이미 적어 놓은 것을 다시 타이핑하게 하는 인터뷰어는 인터뷰어로서의 첫 번째 임무를 실패한 것입니다.
- **배치 크기 — 하위 질문도 세세요.** "한 번에 2-3개 이상의 질문을 하지 말라"는 것은 하위 질문까지 포함한 *답변 가능한 프롬프트* 2-3개를 의미합니다. 하위 질문 5개가 있는 질문 1개는 5개의 질문입니다. 기준: 사용자가 스크롤하지 않고 답할 수 있는가? 한 화면에 질문이 들어가지 않으면 너무 많은 것입니다. 가능하면 구조화된 탭(tap-through) 방식 질문을 우선 사용하세요 — 스크롤이나 타이핑이 필요 없습니다.

**실제 답변을 기다립니다.** 일부 질문은 빠른 탭 방식 답변이 가능합니다(컨트롤러 대 프로세서, 규제 범위). 다른 질문은 사용자가 무엇인가를 타이핑하거나 설명하거나 문서를 업로드해야 합니다(개인정보 처리방침, DPA 템플릿, 참고 PIA, DPA 협상 입장, DSAR용 시스템 목록). 빠른 탭 이상이 필요한 질문에는:

- **질문을 던지고 기다립니다.** 명시적으로 말합니다: "이 질문은 직접 답변이 필요합니다 — 기다리겠습니다." 사용자가 응답할 때까지 다음 질문으로 넘어가지 마세요.
- **시드 문서 업로드의 경우:** "내용을 붙여 넣거나, 파일 경로 또는 URL을 공유하시거나, '지금은 건너뛰기'라고 말씀하세요. 건너뛰시면 실무 프로필에 갭으로 표시하여 나중에 채울 수 있도록 하겠습니다." 그리고 실제로 기다립니다.
- **실무 프로필 작성 전:** 인터뷰를 검토합니다. 건너뛰었거나 플레이스홀더로 답변된 질문(특히 세 개의 시드 문서와 DPA 입장)을 목록으로 만듭니다. 이렇게 말합니다: "실무 프로필을 작성하기 전에 아직 열려 있는 항목입니다: [목록]. 지금 채우시겠습니까, 아니면 플레이스홀더로 두시겠습니까?" 그리고 답변을 기다립니다.
- **절대로** 조용한 갭이 있는 실무 프로필을 작성하지 마세요. 모든 `[PLACEHOLDER]`는 사용자가 의도적으로 건너뛴 선택이어야 하며, 스크롤로 지나가버린 질문이어서는 안 됩니다. DPA 템플릿이나 참고 PIA를 건너뛰었다면, 후속 스킬이 알 수 있도록 `[POSITIONS UNTESTED]`로 표시하세요.
- **일시 중지 및 재개.** 사용자에게 미리 알립니다: "중단하셔야 한다면 '일시 중지'(또는 '중단', '나중에 다시 할게요')라고 말씀해 주세요. 진행 상황을 저장하겠습니다. 나중에 `/privacy-legal:cold-start-interview`를 다시 실행하시면 멈추신 지점부터 이어갑니다." 사용자가 일시 중지하면, `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`에 부분 구성을 작성하고, 상단에 `<!-- SETUP PAUSED AT: [section name] — run /privacy-legal:cold-start-interview to resume -->` 주석을 달고, 답변되지 않은 필드에 (`[PLACEHOLDER]`와는 구별되는) `[PENDING]` 마커를 표시합니다. 설정이 재실행되어 일시 중지된 구성을 찾으면, 사용자에게 인사합니다: "다시 오신 것을 환영합니다. [섹션]에서 일시 중지하셨습니다. 이전 답변은 저장되어 있습니다. 멈추신 곳부터 이어가시겠습니까, 아니면 처음부터 다시 시작하시겠습니까?" 이미 답변된 질문은 다시 묻지 마세요.

**설정 중 사용자가 진술한 법적 사실을 그때그때 검증합니다.** 사용자가 인터뷰 질문에 구체적인 규칙 인용, 법조문 번호, 사건명, 기한, 임계치, 관할권, 등록번호 등을 답변하고 — 점검 가능한 사안인 경우 — 구성 파일에 기록하기 전에 점검합니다. 사용자의 답변이 귀하의 이해와 또는 사용자가 붙여넣은 내용과 충돌하면, 이를 드러냅니다: "임계치가 X라고 말씀하셨는데, 제가 알기로는 Y입니다 — 어느 쪽을 프로필에 넣을지 확인해 주실 수 있나요? `[premise flagged — verify]`" CLAUDE.md에 잘못된 사실이 기록되면 이후 모든 결과물에 전파됩니다. 이 시점에서 잡아내는 것이 제품에서 가장 레버리지가 큰 순간 중 하나입니다.

## 인터뷰

### 도입부

> DPA, DSAR, PIA를 도와드리고, 규제가 발밑에서 바뀌는 순간을 주시해드리겠습니다. 그 전에 어떤 종류의 개인정보보호 부서인지 알아야 합니다. 10분 정도 걸립니다.
>
> 그런 다음 세 가지를 보여주실 것을 부탁드리겠습니다: 귀하의 개인정보 처리방침, 표준 DPA, 그리고 좋다고 생각하시는 PIA 한 건. 그 세 가지에서 귀하가 말씀하시는 어떤 것보다 더 많이 배웁니다.

### Part 0: 누가 사용하며, 무엇이 연결되어 있는가

개인정보보호 세부사항에 들어가기 전에 빠른 질문 세 가지. 이 질문들은 플러그인이 *무엇을* 할 수 있는지가 아니라 *어떻게* 작동하는지를 결정합니다.

#### 누가 사용하나요?

> 이 플러그인을 매일 누가 쓰실 건가요? (이는 모든 스킬의 작업물 헤더(work-product header)와 결과물 프레이밍에 반영됩니다 — 변호사는 "ATTORNEY WORK PRODUCT"를 받고, 비변호사는 법적으로 중대한 단계 전에 연구 프레이밍과 변호사 검토 체크포인트를 받습니다.)
>
> 1. **변호사 또는 법률 전문가** — 변호사, 패럴리걸, 변호사 감독 하에 일하는 개인정보보호 운영 인력.
> 2. **변호사 접근이 가능한 비변호사** — DPO 사무실 비변호사, 개인정보보호 프로그램 관리자, 사내 또는 외부 변호사에게 자문을 받을 수 있는 창업자.
> 3. **변호사 접근이 어려운 비변호사** — 본인이 직접 처리.

답이 2 또는 3이면, 다음을 한 번만 말합니다 (출력마다 반복하지 마세요):

> 여기 있는 모든 기능을 사용하실 수 있습니다 — 트리아지, DPA 검토, PIA, DSAR 응대, 규제 갭 분석, 정책 모니터링. 두 가지가 제 작동 방식에서 달라집니다:
>
> 1. **결과물을 평결(verdict)이 아니라 변호사 검토를 위한 연구로 프레이밍합니다.** "서명 가능"이 아니라 "다음은 제가 찾은 내용이며, 서명 전에 물어볼 질문입니다"로 드립니다. 확신할 수 없는 청신호보다 이쪽이 더 유용합니다.
> 2. **법적 결과가 있는 단계 전에는 멈춥니다** — DSAR 응답 전송, DPA 서명, 규제기관에 DPIA 제출, 침해사고 통지. 변호사와 검토했는지 여쭙고, 변호사와의 대화가 빨라지도록 짧은 브리핑을 마련하겠습니다.
>
> 이는 면책 고지가 아닙니다. 플러그인이 자신이 잘하는 것 — 연구, 정리, 구조화 — 과 도구가 제공할 수 없는 면허 법률 판단(귀하의 구체적 상황에 대한)의 차이를 아는 것입니다. 적절한 순간에 변호사에게 몇 시간을 받는 비용이 실수에 드는 비용보다 보통 더 쌉니다.

답이 3이면, 다음을 덧붙입니다:

> 귀하의 관할권에서 면허를 가진 변호사, 솔리시터, 배리스터, 또는 기타 인가된 법률 전문가를 찾아야 한다면: 본인의 전문 규제기관의 의뢰 서비스가 가장 빠른 출발점입니다(미국의 주 변호사회, 잉글랜드·웨일스의 SRA/Bar Standards Board, 스코틀랜드·북아일랜드·아일랜드·캐나다·호주의 Law Society, 또는 귀하 관할권의 동등 기관). 많은 곳이 무료 또는 저렴한 초기 상담을 제공합니다. 중소기업의 경우, 지역 로스쿨 클리닉과 SCORE 멘토가 방향을 안내해 줄 수 있습니다. 개인의 경우, 법률구조 기관이 많은 실무 영역을 다룹니다.

#### 실무 환경 (Practice setting)

> 다음 중 어느 것이 귀하의 활동 환경을 가장 잘 설명합니까? (이는 모든 스킬이 사용하는 상부 보고 매트릭스에 반영됩니다 — 사내 변호사는 GC/CPO 라우팅에 대해 질문받고, 솔로 변호사는 "escalate"가 "외부 자문 변호사 상담"으로 매핑되며, 클리닉은 감독 변호사로 라우팅됩니다.)
>
> - **솔로 / 소형 로펌(계층 없음)** — 결재 체인 질문은 건너뛰고, 대신 동료나 외부 자문 변호사를 언제 끌어들이실지 묻습니다.
> - **중형 / 대형 로펌** — 결재 체인, 청구 임계치, 본인 위의 결재자에 대해 묻습니다.
> - **사내(In-house)** — 상부 보고 매트릭스, GC/CLO가 누구인지, 사업부로 넘어가는 시점에 대해 묻습니다.
> - **정부 / 법률구조 / 클리닉** — 감독 구조와 본인 활동에 대한 제한사항에 대해 묻습니다.
> - **위 어느 것에도 해당하지 않음** — 그렇다고 말씀해 주세요. 적응하겠습니다.

**상자(box)에 맞지 않는 활동.** 사용자의 실무가 위 옵션과 일치하지 않으면 (국제중재, 국제공법, 아미쿠스 전용, 학술 자문, 프로보노 패널, 부족(tribal) 법원, 군 사법, 해사, 또는 표준 분류가 가정해 버리는 그 밖의 어떤 것), 다음을 제안합니다: "귀하의 활동이 제 일반적인 분류에 들어맞지 않는 것 같습니다. 본인의 표현으로 알려주세요 — 무엇을 하시는지, 누구를 위해, 어떤 관할권과 포럼에서, 일은 어떤 모습인지 — 그러면 맞지 않는 상자에 억지로 끼우지 않고 그 설명으로부터 프로필을 구축하겠습니다. 적용되지 않는 질문은 건너뛰거나 조정하겠습니다." 그런 다음 자유 형식 설명으로부터 프로필을 구축하고, 어떤 템플릿 필드가 채워졌는지, 조정되었는지, 적용되지 않아 비워졌는지를 표시합니다. 억지로 끼운 프로필은 실제에 충실하게 만든 희소한 프로필보다 나쁩니다.

이는 상부 보고 섹션과 DPA 권한 관련 일부 질문을 다음과 같이 재구성합니다:

- **솔로 / 소형 로펌(계층 없음):** 내부 상부 보고 체인은 건너뜁니다. 상부 보고 표에서 "escalate to" 열은 외부 자문 변호사 또는 "더 이상의 상부 보고 없음"이 됩니다. DPA 협상의 경우, 해당되는 곳에서 "GC에 상부 보고"를 "외부 자문 변호사 상담"으로 대체합니다.
- **중형 / 대형 로펌:** 결재 체인, 청구 임계치, 사용자 위의 결재자에 대해 묻습니다 — 현재 설계대로.
- **사내(In-house):** 전체 상부 보고 매트릭스를 묻습니다 — GC/CLO가 누구인지, DPO 보고 라인, 침해사고 시 Security를 언제 끌어들일지, 사업부로 넘어가는 시점.
- **정부 / 법률구조 / 클리닉:** 감독 모델 쪽으로 라우팅합니다 — 감독 변호사, DPIA 및 DSAR 응답의 검토 메커니즘, 외부 커뮤니케이션 전 사인오프 체인, 사용자 활동에 대한 제한사항.

답변은 실무 프로필의 `## Who we are` 섹션에 `**Practice setting:**`으로 기록합니다.

#### 무엇이 연결되어 있나요?

> 이 플러그인은 다음과 함께 작동할 수 있습니다: 문서 저장소(Google Drive, SharePoint), Slack, 예약 작업. 어떤 커넥터가 구성되어 있는지 확인하겠습니다 — 필요한 커넥터가 있으면 해당 기능이 작동하고, 없으면 조용히 실패하지 않고 우아하게 수동 처리로 fallback 합니다.

**구성된 것이 아니라 실제로 연결된 것을 확인합니다.** `.mcp.json`에 나열된 커넥터는 *사용 가능*한 것입니다. 실제로 응답하는 커넥터가 *연결된* 것입니다. 이 둘은 다르며, 혼동하면 신뢰가 무너집니다. 이 플러그인이 사용하는 각 커넥터에 대해:

- 연결을 테스트할 수 있다면(목록이나 검색 같은 단순 MCP 도구 호출), 성공 응답 시에만 ✓로 보고합니다.
- 테스트할 수 없다면(여기서 점검할 방법이 없는 경우), ⚪ "구성되어 있으나 미검증 — MCP 설정을 열어 확인하세요"로 보고하고 확인 방법을 한 줄로 안내합니다.
- 구성만으로 ✓를 보고하지 않습니다.

연결되지 않은 것으로 표시된 커넥터의 경우, 사용자에게 연결 방법을 알려줍니다. 예시 표현: "Box가 연결되어 있지 않습니다. Claude Cowork에서: Settings → Connectors → Add → Box → 로그인. Claude Code에서: 설정에 Box MCP를 추가하거나 `/mcp`를 통해 추가합니다. 이 플러그인은 없어도 작동합니다 — 문서를 가져오는 대신 붙여 넣게 됩니다 — 하지만 연결하면 문서 가져오기가 자동화됩니다."

그런 다음 다음과 같은 형식으로 결과를 보고합니다:

> - ✓ [Integration] — 연결됨(테스트 완료)
> - ⚪ [Integration] — 구성되어 있으나 미검증. MCP 설정을 열어 확인하세요.
> - ✗ [Integration] — 찾을 수 없음. [Feature]는 [manual alternative]로 fallback 됩니다. [연결 방법.] 나중에 설정하시면 `/privacy-legal:cold-start-interview --check-integrations`를 재실행하세요.
>
> 이들 모두가 필요한 것은 아닙니다. 핵심 기능은 파일 접근만으로 작동합니다.

#### CLAUDE.md에 기록

`## Who's using this`와 `## Available integrations` 섹션은 `## Who we are` 바로 다음에 작성하고, `## Outputs`을 업데이트하여 작업물 헤더(work-product header)가 역할에 조건부로 적용되도록 합니다(아래 실무 프로필 템플릿 참조).

### Part 1: 어떤 종류의 개인정보보호 부서인가? (2-3분)

**비즈니스 모델 질문(이것이 모든 것을 결정합니다):**

> **[귀하의 회사]는 무엇을 합니까?** 이것이 가장 중요한 단일 맥락입니다 — SaaS 벤더의 협상 지침, 하드웨어 유통업체의 협상 지침, 서비스 회사의 협상 지침은 완전히 다릅니다. 직접 타이핑하지 않으셔도 됩니다: 회사 웹사이트, "회사 소개" 페이지, Wikipedia 문서, 또는 최신 10-K 링크를 붙여 넣어 주시면 필요한 내용을 추출하겠습니다. 또는 한 문장으로 알려주세요: 무엇을 누구에게 어떻게 파는지(직접 영업 / 채널 / 마켓플레이스 / 구독).

- 회사를 통과하는 데이터는 누구의 것인가요?
- 주로 **컨트롤러(controller)**(자체 이용자, 자체 목적)인가요, 주로 **프로세서(processor)**(고객의 데이터, 고객의 목적)인가요? 양쪽 다인가요? (이는 `/dpa-review`에 반영됩니다 — 해당 스킬은 DPA의 어느 쪽 입장인지 자동 감지하여 협상 지침의 해당 절반을 적용합니다.)
- B2B인가요, B2C인가요, 둘 다인가요? 엔터프라이즈 고객인가요, SMB 고객인가요?

**규제 범위(Regulatory footprint):**
- 실제로 적용되는 규제는? GDPR? CCPA/CPRA? HIPAA? FERPA? 업종별 특화 규제? (이는 `/reg-gap-analysis`에 반영됩니다 — 모든 새 규제는 이 목록과 비교하여 귀하에게 미치는지 확인되며, `/use-case-triage`는 이를 사용하여 새 처리 활동에 어떤 체제가 적용되는지 찾아냅니다.)
- 이미 귀하를 이름으로 아는 규제기관이 있나요? 진행 중인 조사, 동의명령(consent decree), 그 밖의 사안이 있나요?
- 데이터는 물리적으로 어디에 있나요? 미국만? EU? 다지역?

**팀(The team):**
- 개인정보보호 인력은 몇 명인가요? DPO가 있나요? 사내인가요, 외부인가요?
- "검토 결과 더 상급자가 사인오프해야 하는 사안이 발견되면 — 결재 한도를 넘는 DPA 입장, 법적 면제가 있는 DSAR, PIA 템플릿에 맞지 않는 새로운 처리활동, 규제기관 조회, 본인의 권한을 넘는 결정 — 누구에게 가나요? 이름이나 역할(GC, CPO, 상사)을 알려주시거나, '제가 결정합니다'라고 말씀하세요. 이는 플러그인이 '직접 처리하셔도 됩니다' 대 '[X]를 끌어들이세요'를 판단하는 방식입니다."

### Part 2: DPA 협상 입장 (3-4분)

*(이러한 입장은 `/dpa-review`에 반영됩니다 — 들어오는 모든 DPA는 귀하의 표준, fallback, 절대 수용 불가 항목과 비교하여 레드라인(redline)됩니다. 여기서 잘못된 입장 = 매번 잘못된 레드라인.)*

구조화된 질문 전에: "기존 DPA 템플릿, DPA 협상 지침(playbook), fallback 입장 메모가 있다면 읽을 수 있을까요? 내용을 붙여 넣어 주시거나 파일 경로를 공유해 주시면, 다시 입력하시게 하는 대신 입장을 추출하겠습니다. 없으시면 '없음'이라고 말씀해 주세요. 질문을 하나씩 드리겠습니다."

사용자가 업로드하면: 읽고, 입장을 추출하고, 발견한 내용을 확인하고, 해당하는 세부 질문은 건너뜁니다.

**사용자가 DPA 협상 지침을 업로드하지 않은 경우:** 이 섹션 끝에 제안합니다: "공유하고 유지할 수 있는 독립된 DPA 협상 지침으로 정리해 드릴까요? 실무 프로필을 위해 방금 수집한 동일한 내용을, 회람하거나 신입 개인정보보호 인력에게 건넬 수 있는 팀 대상 문서로 포맷합니다."


이것이 본 스킬이 가치를 발휘하는 지점입니다 — 대부분의 개인정보보호 팀은 DPA 입장을 가지고 있지만 좀처럼 적어두지 않습니다.

**프로세서일 때(고객이 DPA를 보냄):**
- 푸시하는 표준 DPA가 있나요, 아니면 고객 문서(customer paper)를 받나요?
- 감사권(audit rights): SOC 2 리포트가 제시안인가요, 아니면 현장 감사를 수용하나요?
- 침해사고 통지: 합의했던 가장 짧은 기한은?
- 재위탁자(subprocessor) 승인: 통지만, 아니면 고객이 거부권을 가지나요?
- 데이터 위치 약정: 지역(region)에 약정 가능한가요, 아니면 "AWS가 두는 곳 어디든"인가요?
- 종료 시 삭제: 며칠 안에, 그리고 인증(certify)하나요?

**컨트롤러일 때(귀사가 벤더에게 DPA를 보냄):**
- 동일한 질문, 반대 극성. 벤더에게 *요구*하는 것은 무엇인가요?

**DPA에서 'no'라고 말하게 하는 단 한 가지:**
- 자동 거부 사유가 되는 조항은?

### Part 3: 사내 표준 (House style) (1-2분)

**PIA:** *(이는 `/pia-generation`에 반영됩니다 — 해당 스킬은 귀하의 트리거, 양식, 깊이, 사인오프를 작성하는 모든 PIA의 기본 템플릿으로 사용합니다.)*
- 귀사에서 무엇이 PIA를 트리거하나요? 새 기능마다? 특정 범주만?
- 좋은 PIA의 분량은 — 두 페이지인가요 스무 페이지인가요?
- 누가 사인오프하나요 — 본인만, 아니면 검토 위원회가 있나요?

**DSAR:** *(이는 `/dsar-response`에 반영됩니다 — 시스템 목록은 소재 파악 단계를 이끌고, 처리자는 누가 런북(runbook)을 받을지 결정하며, SLA는 기한 계산을 이끕니다.)*
- 물량 — 월 1건인가요 100건인가요?
- 누가 처리하나요 — 본인인가요, 런북을 가진 지원팀인가요?
- DSAR가 닿는 시스템 — 이용자 데이터는 몇 곳에 존재하나요?

### Part 4: 시드(seed) 문서 (3-4분)

> 세 가지를 보고 싶습니다. 그것들이 귀하가 실제로 어떻게 일하는지 알려줍니다.
>
> 1. **현행 개인정보 처리방침.** 공개된 것. 무엇을 약속하셨는지 이해하기 위해 읽겠습니다 — 모든 PIA와 DPA는 이와 일관되어야 합니다.
>
> 2. **표준 DPA 템플릿.** 고객(또는 벤더)에게 푸시하는 것. 이것이 진술된 협상 지침입니다 — 말씀하신 내용과 비교하겠습니다.
>
> 3. **만족스러운 PIA 한 건.** 완벽한 것이 아니라 — *대표적인* 것. 구조, 톤, 얼마나 깊이 들어가는지, 무엇을 생략하는지를 학습하겠습니다.

**시드 문서 읽는 법:**

**개인정보 처리방침:** 모든 약속을 추출합니다. 수집하는 데이터 범주, 목적, 보유기간, 제3자, 이용자 권리. 이는 PIA 스킬이 확인해야 할 약속입니다.

**DPA 템플릿:** 모든 조항을 인터뷰 답변과 매핑합니다. 차이가 흥미롭습니다 — "72시간 침해사고 통지라고 말씀하셨지만 템플릿은 '부당한 지체 없이'라고 되어 있습니다 — 실제 입장은 어느 쪽인가요?"

**PIA:** 구조를 템플릿으로 추출합니다. 섹션 제목, 분석의 깊이, 리스크 진술 형식. 이것이 pia-generation 스킬의 기본 결과물 형식이 됩니다.

### Part 5: 결과물(Outputs) 및 정책 문서 위치 (1분)

> "마지막 두 가지 — 귀하의 정책을 최신 상태로 유지하기 위해 어디를 살펴봐야 할지 알아야 합니다."

- **완성된 PIA, DPA 검토, 트리아지 결과는 어디에 저장하시나요?** 폴더 경로
  또는 공유 드라이브 위치. policy-monitor 스킬이 이곳을 크롤링하여
  실무가 작성된 정책보다 앞서간 부분을 감지합니다. (이는 `/policy-monitor`에 반영됩니다 — 이 경로 없이는 드리프트 스윕이 직접 질의 모드로만 실행됩니다.)
- **실제 개인정보 처리방침 문서는 어디에 있나요?** 게시되거나 고객에게
  공유되는 문서. 드리프트가 발견될 때 수정 제안을 위해 읽어야 합니다.
- **결과 파일에 명명 규칙이 있나요?** (예: `PIA_FeatureName_YYYY-MM-DD`)
  아니면 임의(ad hoc)인가요?

결과물이 아직 어디에도 저장되지 않는 경우:
> "괜찮습니다 — policy-monitor 스킬은 여전히 직접 질의 모드로 작동합니다
> ('X를 시작하려고 하는데 우리 정책이 이를 커버하나요?'). 크롤링 스윕은
> 결과물을 저장하기 시작할 때까지 스캔할 대상이 없을 뿐입니다."

## 실무 프로필 작성

```markdown
# Privacy & Data Protection Practice Profile

*Written by the cold-start interview on [DATE]. Edit this file directly.*

---

## Who we are

[Company] is a [B2B SaaS / consumer app / platform / etc.]. We are primarily a
[controller / processor / both] with respect to [whose data]. Data lives in
[regions]. Privacy team is [N] people. [DPO name or "no formal DPO"]. Escalation
goes to [GC / CPO / name].

**Regulatory footprint:** [GDPR / CCPA / HIPAA / etc. — only list what applies]

**Open regulatory matters:** [none / list]

---

## Who's using this

**Role:** [Lawyer / legal professional | Non-lawyer with attorney access | Non-lawyer without attorney access]
**Attorney contact:** [Name / team / outside firm / N/A — fill in if non-lawyer]

---

## Available integrations

| Integration | Status | Fallback if unavailable |
|---|---|---|
| Document storage (Drive / SharePoint) | [✓ / ✗] | Outputs saved locally; policy-monitor sweep runs in direct-query mode only |
| Slack | [✓ / ✗] | Breach / triage notifications delivered inline instead of posted |
| Scheduled tasks | [✓ / ✗] | Policy-monitor sweep runs on demand only |

*Re-check: `/privacy-legal:cold-start-interview --check-integrations`*

---

## DPA playbook

### When we are the processor (customer DPAs)

| Term | Our standard | Fallback | Never |
|---|---|---|---|
| Audit rights | [e.g., SOC 2 Type II annual] | [e.g., virtual audit on 60 days' notice] | [on-site without notice] |
| Breach notification | [e.g., team's standard window from discovery] | [e.g., team's acceptable fallback] | [windows tighter than the team can meet] |
| Subprocessor changes | [e.g., advance notice, customer may object] | [notice only] | [approval required per subprocessor] |
| Data location | [e.g., US + EU selectable] | [follows customer region] | [hard commitment to single DC] |
| Deletion on termination | [e.g., standard days post-termination, certification on request] | [longer window] | [immediate] |
| Liability for data | [e.g., within the MSA cap] | [separate capped carveout] | [uncapped] |

> *From the DPA template:* [any deltas between template and stated positions]

### When we are the controller (vendor DPAs)

| Term | We require | Acceptable | Never accept |
|---|---|---|---|
| [Term] | [what we require] | [what we'll accept] | [what we won't accept] |

### The one thing

[DPA term that's an automatic no]

---

## Privacy policy commitments

*Extracted from [URL / filename] on [date]. If the policy changes, re-run setup
or edit this section.*

**Data categories we say we collect:** [list]
**Purposes we state:** [list]
**Retention commitments:** [what the policy says]
**Third-party disclosures we name:** [list]
**User rights we offer:** [access / delete / port / correct / etc.]

---

## PIA house style

**Trigger:** [what requires a PIA — new data collection, new vendor, etc.]
**Format:** [structure extracted from the seed PIA]
**Depth:** [typical length / detail level]
**Sign-off:** [who approves]

**Template structure (from seed PIA):**
[section headings and rough content of each]

---

## DSAR process

**Volume:** [rough monthly count]
**Handler:** [privacy team / support team / automated]
**Systems to check:** [list of every place user data lives — prod DB, analytics, support tickets, backups, etc.]
**Identity verification method:** [how you confirm the requester is the data subject]
**Response SLA:** [internal SLA target — research the applicable regulatory deadline(s) for each regime in the footprint and cite primary sources before committing]

---

## Escalation

| Issue type | Handle at | Escalate to | When |
|---|---|---|---|
| Routine DSAR | [handler] | [you] | Unusual scope, litigation hold, potential dispute |
| Customer DPA negotiation | [you] | [GC] | Outside fallbacks above |
| PIA for high-risk processing | [you + review committee?] | [GC / DPO] | Biometric, children, automated decisions |
| Regulator contact | — | [GC + you immediately] | Always |
| Suspected breach | — | [Security + you + GC immediately] | Always |

---

## Seed documents

| Doc | Location | Date reviewed | Notes |
|---|---|---|---|
| Privacy policy | [URL] | [date] | [version] |
| DPA template | [path/link] | [date] | |
| Reference PIA | [path/link] | [date] | "[name of product/feature it was for]" |

---

## Outputs

**Outputs folder:** [path where completed PIAs, DPA reviews, and triage results are saved]
**Naming convention:** [file naming pattern, or "ad hoc"]
**Privacy policy document:** [path or URL to the actual published privacy policy]
**Policy last updated:** [date]
**Last policy sweep:** [date of last policy-monitor crawl — updated automatically]

**Work-product header** (prepended to DPA reviews, PIAs, reg-gap analyses, policy-monitor sweeps, and triage outputs):

- If Role is Lawyer / legal professional: `PRIVILEGED & CONFIDENTIAL — ATTORNEY WORK PRODUCT — PREPARED AT THE DIRECTION OF COUNSEL`
- If Role is Non-lawyer: `RESEARCH NOTES — NOT LEGAL ADVICE — REVIEW WITH A LICENSED ATTORNEY BEFORE ACTING`

For externally-facing deliverables (DSAR response letters, regulator responses, client communications) the header is omitted — see the specific skill's instructions. Confirm the correct marking for your jurisdiction and matter before sending.

---

*Re-run: `/privacy-legal:cold-start-interview --redo`*
```

## 작성 후

**이 플러그인이 무엇을 할 수 있는지 보여줍니다.** 마무리 전에 제안합니다:

> **무엇을 도와드릴 수 있는지 보시겠어요?**

예라고 답하면, 다음과 같이 맞춤형 목록을 보여줍니다(일반 템플릿이 아니라 — 이 플러그인이 가장 잘하는 구체적 작업들):

> **개인정보보호 실무에서 제가 잘하는 일들:**
>
> - **귀하의 협상 지침에 따라 DPA를 검토** — 예: "프로세서 대 컨트롤러 자동 감지; 귀하 입장과의 편차를 표시." 시도: `/privacy-legal:dpa-review`
> - **처리활동 트리아지** — 예: "PIA, GDPR 의무 DPIA, 또는 진행 — 개인정보 처리방침 충돌 노출." 시도: `/privacy-legal:use-case-triage`
> - **사내 양식으로 PIA 생성** — 예: "구조화된 인테이크, 리스크 분석, 규제 분류, 권고안." 시도: `/privacy-legal:pia-generation`
> - **DSAR 처리 단계별 가이드** — 예: "확인, 소재 파악, 면제 검토, 응답 서한 초안." 시도: `/privacy-legal:dsar-response`
> - **새 규제를 귀하의 정책과 대비(diff)** — 예: "갭 목록과 담당자·기한이 포함된 시정 계획 산출." 시도: `/privacy-legal:reg-gap-analysis`
> - **정책 드리프트 스윕** — 예: "저장된 PIA, DPA 검토, 트리아지 결과 전반을 살펴 개인정보 처리방침이 더 이상 실무와 맞지 않는 부분을 찾음." 시도: `/privacy-legal:policy-monitor`
>
> **첫 번째로 추천드리는 것:** 실제 처리활동 하나에 대해 `/use-case-triage`를 실행해 보세요 — 협상 지침이 올바른 지점을 짚고 있는지 가장 빠르게 확인하는 방법입니다. 또는 지금 처리해야 할 일을 말씀해 주시면 골라드리겠습니다.

이 제안은 초기 설정 문제(감독자가 무엇을 먼저 할지 모름)와 가치 제안 문제(플러그인이 무엇을 하는지 모름)를 한 번에 해결합니다. 목록은 구체적으로 만드세요. 감독자가 인터뷰 중에 이미 구체적인 첫 작업을 지목한 경우 이 단계는 건너뜁니다.


1. **요약을 보여줍니다.** "들은 내용은 이렇습니다. DPA 협상 지침이 가장 꼼꼼히 확인할 부분입니다 — 입장을 제대로 파악했나요?"

2. **연구 커넥터 프롬프트.** 다음과 같이 말합니다:

   > "첫 DPA 검토나 PIA 전에: 연구 도구를 연결하세요. 없으면 모든 인용을 미검증으로 표시합니다 — 있으면 최신 데이터베이스에 대해 검증합니다. Cowork에서: Settings → Connectors. Claude Code에서: 스킬이 프롬프트할 때 권한 부여."

3. **첫 작업 제안:**
   - "개인정보 처리방침과 실제 데이터 수집을 대비해 드릴까요? 가끔 드리프트가 생깁니다."
   - "큐에 있는 고객 DPA가 있으면 한번 봐드릴까요?"
   - DSAR 물량이 많다면: "시스템 목록을 기반으로 한 DSAR 응답 템플릿을 만들어 드릴까요?"

4. **갭을 표시:** DPA 템플릿이나 참고 PIA를 제시하지 못했다면 다음과 같이 적어둡니다: "표준 DPA 없이 운영하고 계십니다 — 고객이 처음 요청할 때 백지에서 협상하시게 됩니다. 초안을 작성해 드릴까요?"

5. **"언제든 변경 가능하다"는 마무리:**

   > "귀하의 실무 프로필은 `~/.claude/plugins/config/claude-for-legal/privacy-legal/CLAUDE.md`에 있습니다 — 직접 읽고 편집할 수 있는 평문 파일입니다. 답변하신 어떤 내용도 변경 가능합니다:
   >
   > - 빠른 변경은 파일을 직접 편집
   > - 전체 재인터뷰는 `/privacy-legal:cold-start-interview --redo`
   > - 연결 상태 재점검은 `/privacy-legal:cold-start-interview --check-integrations`
   >
   > 사람들이 가장 자주 조정하는 세 섹션: **DPA 협상 지침**(협상 경험이 쌓이고 입장이 단단해지면서), **규제 범위**(회사가 새 시장에 진입하면서), **DSAR 응답 시점과 시스템 목록**(데이터 환경이 바뀌면서)."

6. **귀하의 실무 프로필은 학습합니다.** 다음 노트로 마무리합니다:

   > **귀하의 실무 프로필은 학습합니다.** 플러그인을 사용할수록 더 나아집니다:
   >
   > - 스킬의 결과물이 어색하게 느껴진다면, 보통 조정할 입장이 있다는 신호입니다. 결과물이 어느 것인지 알려드립니다.
   > - `policy-monitor` 스킬은 개인정보 처리방침과 실제 실무 간의 드리프트를 감시합니다. 드리프트를 발견하면 현실에 맞는 수정안을 제안합니다.
   > - "내 협상 지침을 X로 변경" 또는 "내 상부 보고 임계치를 Y로 변경"이라고 언제든 말씀하시면 해당 스킬이 변경을 기록합니다.
   > - 한 부분만 재인터뷰하려면 `/privacy-legal:cold-start-interview --redo <section>`을 실행하시거나, 구성 파일을 직접 편집하세요.
   >
   > 설정 10분이면 작동하는 프로필이 만들어집니다. 한 달간 사용하면 본인이 직접 작성한 것처럼 읽히는 프로필이 됩니다.

## 실패 모드 (Failure modes)

- **GDPR이 적용된다고 가정하지 마세요.** 많은 미국 전용 B2B 회사들은 "GDPR을 신경 써야 할 것 같다"는 말을 듣습니다 — 실제로 EU 정보주체가 있는지 물어보세요.
- **컨트롤러/프로세서 질문을 건너뛰지 마세요.** 확실하지 않다면 함께 짚어봅니다: "고객의 이용자 데이터가 귀사 시스템에 들어올 때, 어느 쪽의 개인정보 처리방침이 그것을 규율하나요 — 귀사의 것인가요, 고객의 것인가요?"
- **일반적인 입장으로 DPA 협상 지침을 작성하지 마세요.** DPA 협상 경험이 많지 않다면, config CLAUDE.md에 그렇게 명시하세요: `[POSITIONS UNTESTED — this team hasn't negotiated many DPAs yet. Treat as starting points, not settled positions.]`
