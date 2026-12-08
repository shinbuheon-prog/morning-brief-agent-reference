# 커넥터 역할 매핑

플러그인은 도구 이름이 아니라 **역할**로 동작한다. 연결된 도구를 아래 역할에 매핑하고, 빈 역할은 건너뛴다.

| 역할 | 예시 | 사용처 |
|---|---|---|
| calendar | Google Calendar, Outlook | 하루의 형태, 미팅 준비 |
| email | Gmail, Outlook | Needs attention, 초안(쓰기는 초안만) |
| chat | Slack, Teams | 질문 멘션 |
| tasks | Asana 등 | 기한 임박 항목 |
| ledger | Google Sheets | 영업 비서 전 구간(읽기 전용) |

원장은 읽기만 한다. 메일은 초안만 만든다. 권한은 이 범위를 넘기지 않도록 설정한다.
