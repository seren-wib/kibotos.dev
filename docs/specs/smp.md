# <project> Software Maintenance Plan (SMP)

작성일 YYYY-MM-DD. release 뒤에 하는 일을 적는다.

## 1. Routine Maintenance

<!-- dependency update, secret 교체, 비용 확인처럼 반복하는 일. -->

| 할 일 | 주기 | 방법 | 담당 |
| --- | --- | --- | --- |
|  |  |  |  |

## 2. Incident Response

| 감시 대상 | tool | alert 조건 | 받는 곳 |
| --- | --- | --- | --- |
|  |  |  |  |

1. 확인: <log와 dashboard 위치>
2. 임시 조치: <rollback(SIP 3), 기능 끄기>
3. 원인 수정: issue → PR

<!-- 개인정보를 저장할 때만. -->

- 개인정보 유출: 접근 차단 → secret 교체 → 범위 확인 → 72시간 안에 신고·통지

<!-- 장애마다 한 행. -->

| 날짜 | 증상 | 원인 | 조치 (PR) | 재발 방지 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 3. Backup and Restore

<!-- 보관할 data가 있을 때만. restore는 실제로 해 본 날짜를 적는다. -->

| 대상 | 주기 | 저장 위치 | 보존 기간 | 마지막 restore 확인 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

1. <restore 순서>
