# <project> Software Test Plan (STP)

작성일 YYYY-MM-DD. test 이름은 requirement ID로 시작한다. 이 문서와 SDD가 확정되면 구현으로 넘어간다.

## 1. Strategy

![test layers](../images/test-layers.drawio.svg)

<!-- 쓰는 level만 한 행씩: unit, integration, screen, e2e, security, performance, rehearsal. -->

| level | tool | 대상 | 실행 command | 언제 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

- 외부 service(mail, 결제, 외부 API): test에서는 fake만 쓴다. fake로 확인하지 못하는 것: <rehearsal로 확인할 것>
- test DB: <운영 DB와 맞추는 방법, reset 방법>
- 시간과 secret: fake timer, fake 값만 쓴다.
- coverage 목표: <기준과 수치, 측정 command>

## 2. Test Cases

<!-- requirement마다 정상 case와 실패 case. 범위가 있는 입력은 경계값을, 조건이 여럿 겹치는 기능은 조건 조합을 한 줄씩 적는다. SRS 열에는 requirement ID를 적는다. 영역이 여럿이면 ### 2.1 <영역>으로 나눈다. -->

| test | level | SRS | precondition·input | expected |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 3. Acceptance Checklist

<!-- SPMP 2.3 기준을 사람이 확인하는 목록. 끝난 항목은 ☑로 바꾸고 날짜와 근거(test 수, 직접 확인한 것)를 적는다. -->

- ☐ <항목>: YYYY-MM-DD, <근거>
