# 데이터 계약

스킬 사이에서 오가는 중간 산출물의 형태입니다. 필드명은 예시이며 환경에 맞게 바꿉니다.

## DayShape
```json
{
  "date": "2026-11-18",
  "weekday": "Wed",
  "load": "NORMAL",
  "events": [{"start": "09:30", "end": "10:00", "title": "Daily MTG", "external": false, "url": "https://..."}]
}
```
`load`는 HEAVY(회의 5시간 이상 또는 3개 연속) · NORMAL · OPEN(짧은 회의 1개 이하).

## AttentionItem / ResolvedItem
```json
{"title": "≤10단어, 내 표현", "sentence": "출처·핵심 한 문장", "source_phrase": "…에서", "url": "https://...", "kind": "reply|prep|decision"}
```
Needs attention은 실제 도구 결과에 근거해야 하고, 이미 답했거나 이모지로 반응한 스레드는 Resolved로 옮기거나 버린다.

## LedgerRow (재접촉 후보)
```json
{"org": "…", "stage": "파트너십|견적|미팅완료|보류", "days_since_contact": 99, "hold_reason": null, "draft": {"exists": true, "subject": "…"}}
```
제외: 드롭, 대상외.

## DraftRequest
```json
{"to": "원장 또는 기존 스레드의 연락처만", "track": "enterprise-seats|bedrock-package|aws", "thread_id": "…", "language": "ko|ja", "must_not_include": ["가격", "할인", "리드타임", "미확정 금액", "미확정 처리 위치"]}
```
한 메일에는 트랙 하나만 둔다.

## MeetingPrep
```json
{"counterpart": "…", "history": "과거 접점 요약", "recommended_track": "…", "questions": ["…", "…"]}
```

## ActivityLogLine
```
날짜 | 구분 | 조직 | 활동내용 | 스테이지 | 접촉 | 다음 액션
```
확인하지 못한 값은 `-`로 두고, 가정한 값(예: 스테이지)은 페이지에서 가정임을 밝힌다.
