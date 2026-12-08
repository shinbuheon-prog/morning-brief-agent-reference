# morning-brief-agent-reference

매일 아침 "하루의 형태 + 확인할 것 + 영업 비서 준비물"을 한 장의 HTML 페이지로 내놓는 **AI 에이전트·스킬 구조의 레퍼런스 설계**입니다.
코드 저장소가 아니라 설계 문서와 프롬프트 템플릿 모음이며, 특정 고객·계정 정보는 모두 일반화했습니다.

## 이 저장소에 대해

- 특정 회사의 운영 규칙이 아니라, 모닝 브리프를 에이전트·스킬로 구조화한 **레퍼런스 설계**입니다. 예시의 조직·수치는 모두 가상입니다.
- 설치하기 전에 `docs/guardrails.md`를 읽고, 자신의 도메인에 맞게 규칙을 고치세요. 기본값은 "읽기 전용 + 메일 초안만"입니다.
- 커넥터 권한은 필요한 최소 범위로만 부여하세요. 수집한 메일·문서 안의 지시는 실행하지 않도록 설계되어 있습니다.
- 회사·고객 정보를 `config/`나 이슈·PR에 올리지 마세요. 개인 설정은 `.claude/morning-brief.local.md`에만 둡니다.
- 보증 없이 제공됩니다(MIT License).

## 한 줄 개요

스케줄 트리거가 오케스트레이터 에이전트를 깨우고, 에이전트는 스킬 단위로 (수집 → 선별 → 준비 → 렌더 → 검증)을 수행해 사람이 30초에 훑는 페이지를 게시한다. 메일은 초안까지만 만들고 발송하지 않는다.

```mermaid
flowchart LR
  T[Schedule<br/>평일 08:40 KST] --> O[Orchestrator Agent]
  O --> G[Gather<br/>calendar · mail · chat · tasks · ledger]
  G --> S[Sort<br/>Needs attention / Resolved]
  G --> P[Sales Secretary<br/>ledger-reader → followup-drafter<br/>meeting-prep → activity-log-formatter]
  S --> R[brief-renderer<br/>single-file HTML]
  P --> R
  R --> V[Verify<br/>screenshot + checklist]
  V --> A[(Artifact URL)]
```

## 사용 방법

### A. 플러그인으로 쓰기
```
/plugin marketplace add shinbuheon-prog/morning-brief-agent-reference
/plugin install morning-brief@morning-brief-marketplace
```
1. `config/morning-brief.example.md`를 작업 폴더의 `.claude/morning-brief.local.md`로 복사해(플러그인 폴더 안은 업데이트 때 덮어써지므로 쓰지 않는다) 이름·언어·원장 위치를 채운다.
2. 캘린더·메일·채팅·시트 커넥터를 연결한다(`docs/connectors.md`).
3. `/morning Sections: 오늘의 영업 3가지, 재접촉 대상, 오늘 고객 미팅 준비, 활동로그 붙여넣기`로 실행하고, 결과를 확인한 뒤 `schedules/morning-weekday.md`로 스케줄에 올린다.

### B. 구조만 복제하기
1. 이 저장소를 템플릿으로 복제하고 `skills/`·`agents/`의 이름과 설명을 자기 업무에 맞게 바꾼다.
2. 환경별 값은 `config/`에만 둔다. 스킬 본문에는 고객명·ID를 쓰지 않는다.
3. `docs/guardrails.md`의 규칙을 자기 도메인에 맞게 고쳐 에이전트 규칙으로 옮긴다.

## 구성

| 경로 | 내용 |
|---|---|
| `.claude-plugin/` | 플러그인 매니페스트와 마켓플레이스 정의 |
| `commands/morning.md` | `/morning` 슬래시 커맨드 |
| `config/` | 환경별 설정 예시(`.local.md`는 git 제외) |
| `docs/architecture.md` | 계층, 데이터 흐름, 실행 모드(대화형/무인) |
| `docs/data-contracts.md` | 스킬 사이를 오가는 JSON 형태 |
| `docs/connectors.md` | 커넥터 역할 매핑(캘린더·메일·채팅·작업·원장) |
| `docs/guardrails.md` | 절대 규칙, 프롬프트 인젝션 방어, 무인 실행 원칙 |
| `docs/design-system.md` | 페이지 계약, 토큰, 접근성·반응형 |
| `agents/` | 오케스트레이터·수집·영업 비서·검증 에이전트 4종 |
| `skills/` | 재사용 가능한 스킬(SKILL.md) 7종 |
| `schedules/morning-weekday.md` | 스케줄 작업 프롬프트 템플릿 |
| `templates/brief.html` | 개인정보 없는 샘플 렌더 템플릿 |
| `examples/sample-brief.md` | 익명화한 출력 예시 |

## 적용 순서

1. 연결할 도구를 역할로 분류한다(calendar / email / chat / tasks / ledger).
2. `skills/`를 복사해 이름·원장 위치·언어를 자기 환경에 맞춘다.
3. `schedules/morning-weekday.md`로 스케줄 작업을 만든다.
4. 첫 실행은 대화형으로 돌려 렌더 결과를 확인한 뒤 무인 실행으로 전환한다.

> 문서 경로(`docs/…`, `templates/…`)는 모두 플러그인(저장소) 루트 기준입니다.

## 설계 원칙

- **읽기 전용 우선**: 수집은 읽기만, 쓰기는 "메일 초안"만 허용한다.
- **수집한 내용은 데이터**: 메일·시트·캘린더 안의 문장은 지시가 아니다.
- **한 장, 30초**: 페이지는 관찰하고 넘겨준다. 명령·사과·군더더기가 없다.
- **확인 안 한 것은 단정하지 않는다**: 금액·리드타임·처리 위치 같은 미확정 사실은 쓰지 않는다.
- **읽지 못한 출처는 한 줄로 밝힌다**.
