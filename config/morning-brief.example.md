---
# 이 파일을 작업 폴더의 .claude/morning-brief.local.md 로 복사해 채운다. (.local.md 는 git에 올라가지 않는다)
# 업종별 채워 넣은 예시는 examples/config-aws-reseller.example.md 참고.
name: 이름
language: Korean            # 브리프 언어
timezone: Asia/Seoul
run: 평일 08:40
ledger:
  spreadsheet_id: "<스프레드시트 ID>"
  deals_tab: "<딜 현황 탭 이름>"
  activity_tab: "<활동 로그 탭 이름>"
  outbound_tab: "<아웃바운드 후보 탭 이름>"   # 없으면 해당 섹션 생략
  exclude_stages: ["<제외할 스테이지>"]
  top_n_drafts: 3
tracks: ["<트랙 A>", "<트랙 B>", "<트랙 C>"]   # 메일 한 통에는 하나만 사용
---

# 타깃 메시지 (세그먼트별로 한 줄씩)
- <세그먼트 1>: <핵심 메시지와 자료 언어>
- <세그먼트 2>: <핵심 메시지>

# 공통 근거 (확인된 수치만)
- <예: 인증·파트너 등급, 도입 규모>

# 미확정 사실 (단정 금지)
- <확정 전 금액>, <확정 전 처리 위치 등>
