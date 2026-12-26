# <project> Software Design Description (SDD)

작성일 YYYY-MM-DD. 코드는 이 문서를 따른다. 둘이 어긋나면 같은 PR에서 한쪽을 고친다. 이 문서와 STP가 확정되면 구현으로 넘어간다.

## 1. Architecture

![system architecture](../images/system-architecture.drawio.svg)

<!-- deploy 단위, 누가 누구와 통신하는지, data가 어디 있는지를 문장으로 적는다. 기술을 고른 이유와 버린 대안은 docs/adr/에 쓴다. -->

-

<!-- 외부 service를 쓸 때만. 한도는 quota, 요금, rate limit. -->

| 외부 service | 쓰는 곳 | 한도 | 실패하면 |
| --- | --- | --- | --- |
|  |  |  |  |

### 1.1 Directory Structure

```
<repo>/
  src/        #
```

## 2. Components

<!-- class로 짜는 코드가 있을 때만. -->

![class diagram](../images/class-diagram.drawio.svg)

<!-- component마다 ### 하나. 처리 순서, 상태 변화, error를 여기 모은다. class·function 목록은 코드가 원본이라 적지 않는다. -->

### 2.1 <component>

- 책임:
- dependency: <다른 component나 외부 service 이름>
- 구현 위치: <directory나 module>

<!-- 상태가 셋 이상인 object가 있을 때만. object마다 그림 하나와 표 하나. -->

![<object> state machine](../images/state-<object>.drawio.svg)

| 상태 | event | 다음 상태 |
| --- | --- | --- |
|  |  |  |

<!-- 주체가 셋 이상이거나 순서가 틀리면 data가 깨지는 flow만 sequence diagram을 코드보다 먼저 그린다. -->

![UC-nn <name> sequence](../images/sequence-uc<nn>-<name>.drawio.svg)

<!-- 기능마다 #### 하나. heading에 FR ID를 적는다. 새 기능은 끝 번호 다음에 붙인다. -->

#### 2.1.1 <feature> (FR-n)

- 입구: <API 경로, 화면 event, command>
- input:
- processing:
- output:
- error:

## 3. Data Model

<!-- 저장하는 data가 있을 때만. DB면 physical ERD와 CRUDE matrix를 둔다. -->

![physical ERD](../images/erd-physical.drawio.svg)

![CRUDE matrix](../images/crude-matrix.drawio.svg)

### 3.1 <table이나 file 형식>

| 열 | type | 제약·기본값 | requirement |
| --- | --- | --- | --- |
|  |  |  |  |

- index: <열과 그 index를 쓰는 query>

## 4. Screens

<!-- 화면이 있을 때만. 먼저 화면 경로 전부. -->

```
/
```

- 공통 규칙: <font, 색, layout. design system이 있으면 위치만>

### 4.1 SCR-01 <screen> (FR-n)

![SCR-01 <screen> wireframe](../images/wireframe-SCR-01.drawio.svg)

- data: <무엇을 어디서 가져오는지>
- 빈 화면·error:

<!-- wireframe의 part마다 한 행. part ID는 <화면 ID>-<두 자리 순번>이고 wireframe에 같은 ID badge를 붙인다. 다른 화면으로 가는 part는 동작에 "→ SCR-02"처럼 적고 wireframe에도 표시한다. -->

| part | 종류 | 동작 |
| --- | --- | --- |
| SCR-01-01 |  |  |

## 5. API

<!-- API가 있을 때만. endpoint 전부와 모든 endpoint가 따르는 규칙. 처리 상세는 2가 원본이다. -->

```
GET  /v1/<path>    <목적 한 줄>
```

- authentication:
- input validation:
- error format:
- pagination:

## 6. Security and Privacy

<!-- login, 결제, 개인정보, 외부에 열린 입구가 있을 때만. 위협 하나에 한 행. -->

| 위협 | 대상 | 막는 대책 | 확인 test |
| --- | --- | --- | --- |
|  |  |  |  |

## 7. Environment

<!-- 이름과 설정 위치만. 값은 절대 적지 않는다. 배포 절차는 SIP에 쓴다. -->

| 변수 | 용도 | 설정 위치 |
| --- | --- | --- |
|  |  |  |
