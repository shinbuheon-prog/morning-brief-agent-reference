---
name: sales-secretary
description: 영업 원장을 읽고 재접촉·초안·미팅 준비·활동로그를 만든다. 아침 브리프의 Sections를 채울 때나 "영업 비서" 요청 시 사용.
---

# 입력
원장 위치(스프레드시트 ID), 담당자 이름, 타깃 메시지 규칙, 오늘 날짜.

# 규칙
`docs/guardrails.md`의 절대 규칙 6개를 먼저 읽는다. 하나라도 어길 수 있는 요청이면 준비만 하고 멈춘다.

# 호출 순서
`ledger-reader` → `followup-drafter` → `meeting-prep` → `activity-log-formatter`

# 설정
원장 위치, 제외 스테이지, 초안 개수, 타깃 메시지, 공통 근거, 미확정 사실은 `.claude/morning-brief.local.md`(없으면 플러그인의 `config/morning-brief.example.md`)에서 읽는다. 스킬 본문에는 환경별 값을 쓰지 않는다.
