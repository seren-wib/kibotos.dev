# <project> Software Installation Plan (SIP)

작성일 YYYY-MM-DD. 이 문서만 보고 배포하고 되돌릴 수 있어야 한다. 첫 배포와 STP 3 acceptance가 끝나면 SMP로 넘어간다.

## 1. Environments

<!-- 환경 변수 이름은 SDD 7이 원본이다. -->

![deployment diagram](../images/deployment-diagram.drawio.svg)

| environment | 주소 | 용도 | 배포 방법 |
| --- | --- | --- | --- |
|  |  |  |  |

## 2. Deployment Procedure

![CI/CD pipeline](../images/cicd-pipeline.drawio.svg)

### 2.1 First Setup

<!-- service마다 한 번 하는 일(계정, domain, secret 등록). secret은 이름만 적는다. -->

1. <할 일>

### 2.2 Deploy

<!-- 배포마다 하는 일. DB migration과 data 이전이 있으면 순서에 넣는다. -->

1. <할 일>

## 3. Verification and Rollback

<!-- 배포 직후 확인할 것. -->

- ☐ <확인할 것과 기대 결과>

- rollback 조건: <무엇이 보이면 되돌리는지>

1. <되돌리는 순서>
