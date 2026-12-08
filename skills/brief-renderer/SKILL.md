---
name: brief-renderer
description: 정리된 브리프 데이터를 단일 HTML 페이지로 렌더하고 아티팩트로 게시한다.
---

# 입력
`DayShape`, `AttentionItem[]`, `ResolvedItem[]`, Sections 데이터, 언어, 이름.

# 절차
1. `docs/design-system.md`의 토큰으로 `:root`를 정의한다(다크 모드 포함).
2. `templates/brief.html`을 바탕으로 막·리스트·표를 채운다. 모든 수집 텍스트는 이스케이프한다.
3. 지형 SVG: 끊기지 않는 선 하나, 점은 선 위에, clay 포인트 하나.
4. 스크린샷으로 확인한 뒤 한 번만 고치고 게시한다. 첫 게시에는 아이콘, 2~4단어 제목, 한 문장 설명을 붙인다.
5. 같은 브리프를 갱신할 때는 새 아티팩트를 만들지 않고 기존 주소에 새 버전으로 게시한다.
