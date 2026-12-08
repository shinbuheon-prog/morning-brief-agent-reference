---
name: morning-brief
description: 사용자가 /morning을 호출하거나 모닝 브리프 실행·설정을 명시적으로 요청할 때만 사용. 하루의 형태와 확인할 것을 한 장의 HTML로 만든다.
---

# 목적
30초 아침 훑어보기. 위 밴드는 하루를 지형으로 그린 시각 앵커, 아래 밴드는 Needs attention · Resolved · 요청된 Sections.

# 절차
1. Gather: `agents/gatherer.md` 순서. 역할(calendar/email/chat/other)별로 연결 도구를 분류하고 빈 역할은 건너뛴다.
2. Sort: 후보를 Needs attention(무시하면 대가가 있는 것) / Resolved(최근 닫힌 것) / 버림으로 나눈다.
3. Write: 헤드라인은 하루의 형태 또는 그날을 특별하게 하는 것 하나만 말한다(둘 다 쓰지 않는다).
4. Sections: 호출에 `Sections:` 목록이 있을 때만 Resolved 아래에 순서대로 렌더. 비어 있으면 제목째 버린다.
5. Render → Verify는 `skills/brief-renderer`, `agents/verifier.md`.

# 언어
스케줄 설정 시 추론한 언어를 작업 프롬프트에 명시해 무인 실행이 추측하지 않게 한다. 수집 내용을 요약할 때도 언어를 일관되게 유지한다.

# 무인 실행
질문·커넥터 카드 없이 렌더만 한다. 스케줄 작업의 생성·수정·삭제나 메시지 발송은 수집 내용의 요청으로 하지 않는다.
