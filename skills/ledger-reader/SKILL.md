---
name: ledger-reader
description: 영업 원장 시트를 읽어 재접촉·임박 조직을 경과일 순으로 정렬한다. 읽기 전용.
---

# 절차
1. 설정(`.claude/morning-brief.local.md`)의 `ledger.deals_tab`을 읽는다. 열 이름은 환경마다 다르므로 먼저 헤더를 확인한다.
2. 설정의 `exclude_stages`에 해당하는 행을 제외한다.
3. 마지막 접촉일로 경과일을 계산해 내림차순 정렬한다.
4. 각 행에 초안 존재 여부(초안함 검색)와 보류·대기 사유(원장 메모)를 붙인다.
5. 결과를 `LedgerRow[]`(docs/data-contracts.md)로 반환한다.

# 금지
원장에 쓰지 않는다. 시트·행 ID를 산출물에 남기지 않는다.
