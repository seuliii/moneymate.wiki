# AI 분석 연동 안내

갱신일: 2026-10-03. **웹은 모의 분석 모드로 동작하며 실제 Python/LLM 연동은 아직 완료되지 않았습니다.** 아래 계약은 파트너 검토 전 초안입니다.

## 기준 문서와 예제

코드와 함께 관리하는 저장소 문서가 계약의 기준입니다. Wiki는 협업 안내와 읽기용 예제를 제공합니다.

- [파트너 API 계약 설명서](https://github.com/seuliii/moneymate/blob/dev/docs/api/partner-contract-v1.md)
- [전체 요청 JSON](https://github.com/seuliii/moneymate/blob/dev/docs/api/examples/monthly-request.json) · [요청 원문](https://raw.githubusercontent.com/seuliii/moneymate/dev/docs/api/examples/monthly-request.json)
- [전체 응답 JSON](https://github.com/seuliii/moneymate/blob/dev/docs/api/examples/monthly-response.json) · [응답 원문](https://raw.githubusercontent.com/seuliii/moneymate/dev/docs/api/examples/monthly-response.json)
- [현재 개발 코드](https://github.com/seuliii/moneymate/tree/dev) · [실행 설명서](https://github.com/seuliii/moneymate/blob/dev/README.md)

예제는 가상 거래를 사용하며 실제 사용자 데이터나 서비스 키를 포함하지 않습니다. 계약이 바뀌면 저장소의 계약·예제·검증 코드를 PR로 함께 수정하고 Wiki도 갱신합니다.

## 역할과 호출 흐름

| 영역 | 담당 |
|---|---|
| C# 웹 | 인증·사용자별 거래 CRUD·통계 계산·리포트 요청/검증/저장·캐시·화면 |
| 파트너 Python | HTTP API·입력 검증·프롬프트/LLM·응답 검증·중복 요청 처리 |
| 공동 | 계약 확정·모델/프롬프트 버전·서비스 인증·통합 검증 |

브라우저 → C# → 집계된 통계 → Python → LLM → C# 응답 검증/저장 → 화면 순서입니다. 브라우저는 Python을 직접 호출하지 않고 Python은 DB에 직접 접속하지 않습니다. 외부 분석을 기다리는 동안 DB 트랜잭션이나 거래 잠금을 유지하지 않습니다.

## Python이 구현할 API

```http
POST /internal/v1/reports/monthly
Content-Type: application/json
Authorization: Bearer <서버 비밀 설정에서 주입한 서비스 키>
```

정상 응답은 HTTP 200입니다. `contractVersion`은 현재 `1.0`이며 응답의 `requestId`는 요청과 같아야 합니다. 서비스 키는 문서·소스·JSON 예제에 기록하지 않습니다.

요청의 `facts`는 C#이 계산한 사실이며 AI가 금액이나 비율을 다시 계산할 필요가 없습니다. 사용자 이름·이메일·사용자 ID·거래 ID·제목·메모는 전달하지 않습니다. `null`은 비교 불가이므로 0으로 바꾸거나 설명 근거로 인용하지 않습니다. `recordingCoverage: unknown`은 기록의 완전성을 알 수 없다는 뜻입니다.

현재 월은 한국 기준 오늘까지, 전월도 같은 일자까지 비교합니다. 과거 월은 전체 월끼리 비교합니다. 월간 수지는 수입에서 지출을 뺀 값이며 실제 계좌 잔액이나 저축액이 아닙니다.

## 응답 검증과 오류 처리

- `report.summary`는 1개, `highlights`, `changesToReview`, `suggestions`는 각각 최대 3개입니다. 빈 배열도 필드를 생략하지 않고 반환합니다.
- 각 항목의 `text`는 공백만으로 구성할 수 없으며 최대 500자입니다. `evidenceIds`는 1개 이상 20개 이하이며 요청의 값이 null이 아닌 사실 ID를 사용합니다.
- 필수 필드 누락·알 수 없는 응답 필드·잘못된 ID/버전·64 KiB를 초과하는 출력은 거절합니다. 문장의 수치와 기간이 근거에 맞는지는 파트너가 별도로 검증합니다.
- 내부 요청은 최대 25초, 전체 리포트 흐름은 최대 60초입니다. Python 503 또는 네트워크 요청 실패만 같은 `requestId`로 최대 1회 재시도합니다. 시간 초과와 계약 오류는 재시도하지 않습니다.
- 외부 C# API에서 계약/서비스 오류는 502, 시간 초과는 504, 같은 사용자·월의 진행 중 요청은 409, 일일 한도 초과는 429입니다. 분석 실패 시 기존 성공 결과를 유지합니다.
- 사용자당 하루 분석 시도 한도는 기본 5회입니다. 캐시 반환과 빈 기록 거절은 차감하지 않으며, 시작 후 실패한 시도는 차감합니다.

현재 동시 요청 가드와 일일 한도는 단일 C# 프로세스의 메모리에서 관리해 재시작 시 초기화됩니다. 다중 인스턴스 운영 전에 공유 저장소/잠금이 필요합니다. 파트너도 같은 `requestId`의 중복 처리를 식별해야 합니다.

## 현재 화면과 연동 전환

로컬 웹의 `/Reports`에서 월을 선택하고 **모의 리포트 생성 / 갱신**을 누르면 C# 통계로 모의 설명을 만들고 저장합니다. 같은 기준의 성공 결과가 있으면 캐시를 반환합니다. 실제 LLM을 호출하지 않습니다.

파트너 서비스가 준비되면 다음 설정을 서버 환경변수에 지정하고 웹을 재시작합니다. 아래 포트는 예시이며 파트너와 확정해야 합니다.

```powershell
$env:Analysis__Mode = 'Http'
$env:Analysis__BaseUrl = 'http://localhost:5090/'
$env:Analysis__ModelKey = 'partner-monthly-v1'
# Analysis__ServiceKey는 서버의 비밀 설정에서 주입합니다.
```

외부 주소에는 HTTPS를 사용하며 HTTP는 루프백 주소에만 허용합니다. 모델·프롬프트 변경 시 `ModelKey`/`PromptVersion`도 변경해 캐시를 구분합니다.

## 파트너와 확정할 항목

1. 계약 JSON 필드·버전과 오류 응답 규칙.
2. Python 프레임워크·포트·호스팅과 서비스 인증/키 교체 방식.
3. LLM 모델·프롬프트 버전과 출력의 수치/기간 검증 방법.
4. `requestId` 처리 상태 저장 방식·보존 기간·시간 초과 후 동작.
5. 실제 서비스 연결 후 정상/오류/시간 초과/중복 요청 검증 일정.

## JSON 예제

아래 전체 예제는 2026-10-03에 등록한 저장소 예제의 스냅샷입니다. 2026-09 가상 거래와 2026-10-01 기준 날짜를 사용합니다. 이후 최신 계약은 위 저장소 링크를 확인하세요.

<details>
<summary>전체 요청 JSON 펼치기</summary>

```json
{
  "contractVersion": "1.0",
  "requestId": "00000000-0000-4000-8000-000000000001",
  "locale": "ko-KR",
  "currency": "KRW",
  "timeZone": "Asia/Seoul",
  "dataVersion": 9,
  "asOfDate": "2026-10-01",
  "month": "2026-09",
  "isCalendarMonthComplete": true,
  "period": {
    "start": "2026-09-01",
    "endInclusive": "2026-09-30",
    "days": 30
  },
  "recordingCoverage": "unknown",
  "recordCount": 5,
  "facts": [
    {
      "id": "income.total",
      "value": 3500000,
      "unit": "KRW"
    },
    {
      "id": "expense.total",
      "value": 154500,
      "unit": "KRW"
    },
    {
      "id": "net.total",
      "value": 3345500,
      "unit": "KRW"
    },
    {
      "id": "expense.dailyAverage",
      "value": 5150,
      "unit": "KRW"
    },
    {
      "id": "comparison.previousExpense",
      "value": 120000,
      "unit": "KRW"
    },
    {
      "id": "comparison.delta",
      "value": 34500,
      "unit": "KRW"
    },
    {
      "id": "comparison.rate",
      "value": 28.75,
      "unit": "percent"
    },
    {
      "id": "category.expense_food.amount",
      "value": 12000,
      "unit": "KRW"
    },
    {
      "id": "category.expense_food.share",
      "value": 7.77,
      "unit": "percent"
    },
    {
      "id": "category.expense_food.delta",
      "value": 0,
      "unit": "KRW"
    },
    {
      "id": "category.expense_food.rate",
      "value": 0,
      "unit": "percent"
    },
    {
      "id": "category.expense_cafe.amount",
      "value": 5500,
      "unit": "KRW"
    },
    {
      "id": "category.expense_cafe.share",
      "value": 3.56,
      "unit": "percent"
    },
    {
      "id": "category.expense_cafe.delta",
      "value": 4500,
      "unit": "KRW"
    },
    {
      "id": "category.expense_cafe.rate",
      "value": 450,
      "unit": "percent"
    },
    {
      "id": "category.expense_shopping.amount",
      "value": 120000,
      "unit": "KRW"
    },
    {
      "id": "category.expense_shopping.share",
      "value": 77.67,
      "unit": "percent"
    },
    {
      "id": "category.expense_shopping.delta",
      "value": 30000,
      "unit": "KRW"
    },
    {
      "id": "category.expense_shopping.rate",
      "value": 33.33,
      "unit": "percent"
    },
    {
      "id": "category.expense_subscription.amount",
      "value": 17000,
      "unit": "KRW"
    },
    {
      "id": "category.expense_subscription.share",
      "value": 11,
      "unit": "percent"
    },
    {
      "id": "category.expense_subscription.delta",
      "value": 0,
      "unit": "KRW"
    },
    {
      "id": "category.expense_subscription.rate",
      "value": 0,
      "unit": "percent"
    }
  ],
  "categories": [
    {
      "code": "expense_food",
      "name": "식비",
      "amount": 12000,
      "previousAmount": 12000,
      "deltaAmount": 0,
      "changeRatePercent": 0,
      "sharePercent": 7.77
    },
    {
      "code": "expense_cafe",
      "name": "카페",
      "amount": 5500,
      "previousAmount": 1000,
      "deltaAmount": 4500,
      "changeRatePercent": 450,
      "sharePercent": 3.56
    },
    {
      "code": "expense_shopping",
      "name": "쇼핑",
      "amount": 120000,
      "previousAmount": 90000,
      "deltaAmount": 30000,
      "changeRatePercent": 33.33,
      "sharePercent": 77.67
    },
    {
      "code": "expense_subscription",
      "name": "구독",
      "amount": 17000,
      "previousAmount": 17000,
      "deltaAmount": 0,
      "changeRatePercent": 0,
      "sharePercent": 11
    }
  ],
  "comparison": {
    "status": "comparable",
    "mode": "full_month",
    "previousPeriod": {
      "start": "2026-08-01",
      "endInclusive": "2026-08-31",
      "days": 31
    },
    "differentDayCounts": true
  },
  "largestExpenses": [
    {
      "date": "2026-09-05",
      "categoryCode": "expense_shopping",
      "amount": 120000
    }
  ],
  "limitations": [
    "기록 완전성은 확인되지 않았습니다.",
    "월간 수지는 실제 계좌 잔액이나 저축액이 아닙니다.",
    "장기 추세 분석 데이터는 제공하지 않았습니다.",
    "비교 기간의 달력 일수가 다릅니다."
  ]
}
```

</details>

<details>
<summary>전체 응답 JSON 펼치기</summary>

```json
{
  "contractVersion": "1.0",
  "requestId": "00000000-0000-4000-8000-000000000001",
  "report": {
    "summary": {
      "text": "등록된 9월 지출은 154,500원으로 전월보다 34,500원 증가했습니다.",
      "evidenceIds": [
        "expense.total",
        "comparison.delta"
      ]
    },
    "highlights": [
      {
        "text": "쇼핑 지출은 120,000원으로 전체 지출의 약 77.7%입니다.",
        "evidenceIds": [
          "category.expense_shopping.amount",
          "category.expense_shopping.share"
        ]
      }
    ],
    "changesToReview": [
      {
        "text": "쇼핑 지출이 전월보다 30,000원 증가했습니다. 일회성 구매인지 확인해볼 수 있습니다.",
        "evidenceIds": [
          "category.expense_shopping.delta"
        ]
      }
    ],
    "suggestions": [
      {
        "text": "다음 달 쇼핑 예정 항목을 기록해보세요.",
        "evidenceIds": [
          "category.expense_shopping.amount"
        ]
      }
    ]
  }
}
```

</details>
