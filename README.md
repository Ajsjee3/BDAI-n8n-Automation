# BDAI-n8n 업무자동화 프로젝트

**기업 공시와 관련 뉴스 제목을 모아 출처를 확인할 수 있는 일일 브리핑을 만드는 n8n 워크플로우입니다.** 기본 대상은 삼성전자입니다. 수신자는 요약에서 관심 있는 항목을 찾고, 메일 하단의 번호와 원문 링크로 내용을 확인할 수 있습니다.

BDAI 13기 「n8n을 활용한 데이터 워크플로우 구축」 8주차 기획과 9주차 구현 과제를 정리했습니다. 워크플로우 JSON 작성과 문서화에 ChatGPT를 활용했습니다.

[워크플로우 JSON](workflows/BDAI_Week9_Finance_Workflow.json) · [구성도 원본](docs/workflow.png) · [실행 방법](#실행-방법) · [데이터베이스 설계](#데이터베이스-설계)

## 워크플로우

![수동 또는 예약 실행 후 공시와 뉴스 제목을 모으고, 중복 제거와 PostgreSQL 저장을 거쳐 AI 요약과 출처를 Gmail로 보내는 12개 노드의 연결 구조](docs/workflow.png)

*원본 JSON의 노드와 연결을 따라 그린 구성도입니다. 실제 실행 결과는 아래 검증 범위에서 구분합니다.*

| 단계 | 처리 방식 |
| --- | --- |
| 실행 | `Manual Trigger`로 직접 시작하거나 `Daily 08 AM`으로 매일 한국 시간 오전 8시에 시작합니다. |
| 수집 | OpenDART에서 7일 전부터 실행일까지의 공시 목록을 최대 20건 조회합니다. Google News RSS에는 기업명과 `when:7d`를 전달합니다. |
| 정리 | 출처별로 같은 URL을 하나만 남기고 공시 최대 20건, 뉴스 최대 10건을 합칩니다. 이 목록의 각 항목에 1부터 번호를 붙입니다. |
| 저장 | PostgreSQL에 기업과 날짜별로 수집 목록을 먼저 기록합니다. |
| 요약 | OpenAI API의 `gpt-4o-mini`에 제목과 날짜, 출처, URL, 번호를 전달합니다. 핵심 내용과 긍정·부정·중립·판단 보류 분류, 확인할 사항을 요청합니다. |
| 발송 | JavaScript로 수집 목록의 번호와 원문 링크를 요약 끝에 붙입니다. 완성된 보고서를 같은 DB 행에 저장한 뒤 Gmail로 전송합니다. |

**해석 범위**  공시명과 뉴스 제목을 사용합니다. 기사 본문, 공시 본문, 주가 시계열은 수집하지 않습니다. 프롬프트에는 근거가 없는 수치를 만들지 않고 판단을 보류할 수 있도록 명시했습니다. 수치나 기업에 대한 평가는 원문에서 확인해야 합니다.

## 실행 방법

### 1. 워크플로우 가져오기

[JSON 파일](workflows/BDAI_Week9_Finance_Workflow.json)을 내려받습니다. n8n에서 새 워크플로우를 열고 오른쪽 위 메뉴의 **Import JSON** 또는 **Import from File**에서 파일을 선택합니다. 원본은 자동 실행이 꺼진 상태입니다.

### 2. 대상 기업과 인증 정보 설정

`Settings` 노드에서 `email`의 예시 주소를 본인이 확인할 수 있는 수신 주소로 바꿉니다. 기본값은 `company = 삼성전자`, `corpCode = 00126380`입니다. 다른 기업으로 변경할 때는 회사명과 OpenDART 고유번호를 함께 바꿉니다. 고유번호는 앞자리 0을 유지하도록 문자열로 입력합니다.

| 연결할 노드 | 설정 |
| --- | --- |
| `OpenDART` | n8n의 Query Auth에 이름을 `crtfc_key`로 지정하고 발급받은 OpenDART 인증키를 값으로 등록합니다. |
| `Google News RSS` | 기업명은 `Settings`에서 가져옵니다. 별도 인증값은 없습니다. |
| `Create Report Table`, `Save Source Data`, `Save AI Report` | 세 노드에 같은 PostgreSQL 연결을 지정합니다. 대상 스키마에서 테이블 생성과 데이터 조회·추가·수정이 가능한지 확인합니다. |
| `AI Financial Summary` | OpenAI API 인증 정보를 선택하고 지정된 모델을 사용할 수 있는지 확인합니다. |
| `Gmail Send` | 메일 발송에 사용할 Gmail 계정을 연결합니다. |

인증키와 DB 비밀번호는 n8n의 Credentials에만 등록합니다. 개인 설정을 반영한 JSON을 다시 공유할 때는 수신 주소, 인증 정보 이름과 ID, 요청 헤더, 고정한 실행 데이터를 확인합니다.

### 3. 한 번 실행하고 결과 확인하기

1. 먼저 `Clean and Deduplicate`까지 실행해 `records`의 제목, 출처, URL과 번호를 확인합니다. 공시가 없는 경우에도 OpenDART 상태 코드가 `013`이면 뉴스로 계속 진행할 수 있습니다.
2. 전체 실행 전 수신 주소와 DB를 확인합니다. **전체 실행 시 외부 API 비용이 발생할 수 있고, 마지막 노드가 실제 메일을 발송합니다.**
3. 아래 쿼리로 저장된 항목 수와 보고서 생성 여부를 확인합니다. 메일 제목은 `[금융 브리핑] 기업명 - YYYY-MM-DD` 형식입니다. 메일 수신 여부는 받은편지함에서 따로 확인합니다.

```sql
SELECT report_date, company,
       jsonb_array_length(sources) AS source_count,
       report IS NOT NULL AS has_report,
       updated_at
FROM bdai_finance_reports
ORDER BY updated_at DESC
LIMIT 5;
```

4. 정기 발송이 필요하면 워크플로우 시간대가 `Asia/Seoul`인지 확인하고 저장한 뒤 n8n에서 게시하거나 활성화합니다.

## 데이터베이스 설계

테이블 `bdai_finance_reports`의 기본키는 **(report_date, company)** 입니다. 기업별로 하루에 한 행을 유지하고, 그날의 수집 목록과 보고서를 함께 조회할 수 있습니다.

| 열 | PostgreSQL 타입 | 용도 |
| --- | --- | --- |
| `report_date` | `date NOT NULL` | 한국 시간 기준 실행일 |
| `company` | `text NOT NULL` | 조회 대상 기업명 |
| `sources` | `jsonb NOT NULL` | 번호, 출처, 제목, 날짜, URL을 담은 배열 |
| `report` | `text` | AI가 생성한 요약과 원문 링크 목록 |
| `updated_at` | `timestamptz DEFAULT now()` | 마지막 저장 시각 |

**같은 날 다시 실행할 때**  `Save Source Data`가 기존 행의 수집 목록을 교체하고 `report`를 `NULL`로 초기화합니다. 이후 AI 요청이 실패하면 이전 보고서가 남지 않습니다. 같은 날짜에 DB 행이 추가되지는 않지만, 마지막 단계까지 다시 실행하면 메일은 재발송될 수 있습니다.

## 검증 범위

- 원본 JSON에서 노드 12개와 연결 11개, 수동 실행과 예약 실행에서 메일 발송 노드까지의 경로를 확인했습니다.
- n8n 편집기에서의 가져오기, 실제 외부 API 응답, PostgreSQL 쓰기, Gmail 수신 및 예약 실행은 아직 검증하지 않았습니다.

## 참고 문서

[OpenDART 공시 검색](https://opendart.fss.or.kr/guide/detail.do?apiGrpCd=DS001&apiId=2019001) · [n8n 워크플로우 가져오기](https://docs.n8n.io/workflows/export-import/) · [Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/) · [Postgres 노드](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/)
