# <project> Documentation Guide (README)

원본은 이 레포의 `docs/specs/`다. 문서마다 파일 하나다.

## Document List

<!-- 상태는 초안, 확정(YYYY-MM-DD) 중 하나. -->

| 문서 | 여기서 찾는 것 | 상태 |
| --- | --- | --- |
| [SPMP](spmp.md) | 문제와 목표, 범위, 일정, 위험, 역할, 비용 |  |
| [SRS](srs.md) | requirement(FR, NFR), use case |  |
| [SDD](sdd.md) | architecture, component, data, 화면, API, security, 환경 변수 |  |
| [STP](stp.md) | test 전략, test case, acceptance checklist |  |
| [SIP](sip.md) | 환경, 배포 절차, 배포 뒤 확인과 rollback |  |
| [SMP](smp.md) | 정기 점검, 장애 대응, backup과 restore |  |
| [SQAP](sqap.md) | 단계별 검증 항목과 검증 기록 |  |
| [ADR](../adr/README.md) | 결정과 이유, 버린 대안 |  |
| [CONTRIBUTING](../../CONTRIBUTING.md) | branch, commit, PR, merge, release 규칙 |  |

## How to Read

1. 위 표에서 문서를 고르고 heading을 먼저 본 뒤 필요한 section만 읽는다.
2. requirement 하나를 따라갈 때는 `grep -rn "<ID>" docs/specs`로 그 ID가 나오는 곳을 찾는다.
