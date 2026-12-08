---
description: 오늘의 모닝 브리프를 만든다. 인자로 Sections 목록을 줄 수 있다.
argument-hint: "[Sections: 항목1, 항목2, ...]"
---

`morning-brief` 스킬을 따라 오늘의 브리프를 만든다.

1. `.claude/morning-brief.local.md`(없으면 플러그인의 `config/morning-brief.example.md` 기본값)를 읽어 이름·언어·시간대·원장 위치·타깃 메시지를 확정한다.
2. `$ARGUMENTS`에 `Sections:`가 있으면 그 순서대로 하위 섹션을 만든다. 영업 비서 섹션이면 `sales-secretary` 에이전트를 호출한다.
3. 렌더·검증·게시는 `brief-renderer` 스킬과 `brief-verifier` 에이전트가 맡는다.
