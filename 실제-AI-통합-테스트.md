# 실제 AI 통합 테스트

갱신일: 2026-10-10. C# 웹과 Python 분석 서비스를 **실제 AI(Gemini)** 로 함께 실행해 리포트 생성을 확인하는 절차입니다. 기준 코드는 [dev 브랜치](https://github.com/seuliii/moneymate/tree/dev)이며, 스크립트와 상세 설명은 저장소의 [로컬 통합 테스트](https://github.com/seuliii/moneymate/blob/dev/docs/local-integration.md) 문서와 같습니다.

> 통합 스크립트의 `-Generator gemini` 옵션은 아직 Windows에서 실행 확인 전입니다. 첫 실행 결과(성공/오류 메시지)를 아래 [결과 기록](#결과-기록)에 남겨 주세요.

## 준비물

| 항목 | 내용 |
|---|---|
| PC | Windows, .NET 10 SDK, Python 3.9 이상, PostgreSQL |
| 프로젝트 | `MoneyMateDev` 폴더, 프로젝트 DB·마이그레이션 완료 ([README](https://github.com/seuliii/moneymate/blob/dev/README.md) 최초 설정) |
| Python 가상환경 | `analysis\.venv` (없으면 아래 2단계에서 생성) |
| Gemini API 키 | https://aistudio.google.com/apikey 에서 **개인 Google 계정**으로 발급. 결제 정보 불필요 |

API 키·비밀번호는 Wiki·저장소·채팅에 올리지 않습니다.

## 실행 방법

모든 명령은 PowerShell에서 `MoneyMateDev` 폴더 기준입니다.

**1. 최신 dev 받기**

```powershell
git checkout dev
git pull
```

**2. Python 패키지 설치**

실제 AI 생성기 추가로 패키지(`httpx`, `anthropic`)가 늘었습니다. 기존 가상환경도 한 번 다시 실행합니다.

```powershell
# 가상환경이 없을 때만
py -m venv .\analysis\.venv

.\analysis\.venv\Scripts\python.exe -m pip install -r .\analysis\requirements-dev.txt
```

**3. Gemini 키 입력**

입력은 화면에 보이지 않고 이 터미널에만 적용됩니다. 터미널을 닫으면 사라집니다.

```powershell
$secure = Read-Host 'Gemini API key' -AsSecureString
$env:GEMINI_API_KEY = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure))
Remove-Variable secure
```

**4. 실행**

같은 터미널에서 실행합니다.

```powershell
powershell -NoProfile -File .\scripts\Start-LocalIntegration.ps1 -Generator gemini
```

실행 정책에 막히는 개인 개발 PC에서는 스크립트 내용을 확인한 뒤 해당 실행에만 `-ExecutionPolicy Bypass`를 붙입니다. 조직이 강제하는 정책은 우회하지 않습니다.

정상 실행 시 출력:

```text
Web: http://localhost:5077/Account/Login
Python: http://127.0.0.1:5090/docs
Mode: HTTP / Gemini API (gemini-3.5-flash-lite). Database: ready.
Logs: ...\artifacts\local-integration\run-...
Keep this terminal open. Press Ctrl+C to stop both services.
```

**5. 종료**: 실행한 터미널에서 **Ctrl+C**. 웹과 Python이 함께 종료됩니다.

`-Generator gemini`를 빼면 기존처럼 규칙 기반 스텁(LLM 없음)으로 실행됩니다.

## 테스트 순서

1. http://localhost:5077/Account/Login 에서 로그인합니다(기존 로컬 계정 또는 회원가입).
2. 거래 목록에서 **이번 달** 수입·지출과 **전월 같은 기간**의 지출을 몇 건 등록합니다.
3. 대시보드에서 합계·카테고리·전월 비교 값을 확인해 둡니다.
4. 리포트(`/Reports`)에서 이번 달을 선택하고 생성합니다.
5. 거래를 바꾸지 않고 다시 생성합니다.
6. 거래 금액을 하나 수정한 뒤 리포트 화면을 다시 엽니다. 재분석 필요 표시를 확인하고 다시 생성합니다.
7. (선택) 전월 기록이 없는 달을 골라 생성합니다.

## 확인할 점

**리포트 내용**

- [ ] 리포트가 수 초 안에 생성되고 화면에 **스텁이 아닌 실제 AI 결과**로 표시된다
- [ ] 문장의 금액·비율이 대시보드 값과 **정확히 같다** (예: 지출 합계, 쇼핑 비중 %)
- [ ] 진행 중인 달은 “전월 **같은 기간**”, 지난 달은 “전월”과 비교한다고 표현한다
- [ ] 전월 기록이 없는 달은 증감·증감률을 말하지 않는다
- [ ] “예산”, “낭비”, “과소비” 같은 추정·평가 표현이 없다

**저장·캐시**

- [ ] 5단계 재생성 시 저장된 리포트를 재사용한다(Python 로그에 새 요청이 생기지 않음)
- [ ] 6단계 거래 수정 후 재분석 필요가 표시되고, 다시 생성하면 새 금액이 반영된다

**로그** (`artifacts\local-integration\run-*\python.err.log`)

- [ ] 생성 1회마다 `gemini report: ... finishReason=STOP inputTokens=... outputTokens=... latencyMs=...` 한 줄이 남는다
- [ ] 로그에 API 키, 거래 금액 등 통계 값, 생성 문장이 **없다**

**오류 처리** (선택)

- [ ] 생성 중 Python만 종료되면 오류 안내가 표시되고 기존 성공 리포트는 유지된다

## 문제 해결

| 증상 | 원인과 조치 |
|---|---|
| `GEMINI_API_KEY is not set in this terminal` | 3단계 키 입력을 **같은 터미널**에서 다시 실행합니다. |
| `Python virtual environment missing` | 2단계에서 가상환경을 만들고 패키지를 설치합니다. |
| `Port 5077(5090) is already in use` | 기존 실행을 종료하거나 `-WebPort 5087 -AnalysisPort 5091`처럼 다른 포트를 지정합니다. |
| `Database is not ready` | 로컬 DB 실행 여부와 마이그레이션을 확인합니다(README 최초 설정). |
| `A service exited` | 출력된 Logs 폴더의 `python.err.log`, `web.err.log`를 확인합니다. Python 쪽 `ModuleNotFoundError`면 2단계 패키지 설치를 다시 실행합니다. |
| 리포트 생성 시 분석 서비스 오류 안내 | `python.err.log`에서 `gemini call failed ... status=` 값을 확인합니다. **429**: 무료 티어 호출 한도 초과, 잠시 후 재시도. **400/403**: 키 오류, 키를 다시 발급·입력. 연결 실패·시간 초과: 네트워크 확인. |
| `invalid report output` 로그 | 모델 출력이 계약 검증(근거 ID 등)에 걸린 경우입니다. 다시 생성해 보고, 반복되면 로그 줄을 공유해 주세요(값은 포함되지 않음). |

## 알아 둘 점

- Gemini **무료 티어**는 입력이 Google 제품 개선에 쓰일 수 있고 분당·일일 호출 한도가 있습니다. 보내는 데이터는 월 통계뿐이며 이름·이메일·거래 제목·메모는 포함하지 않습니다.
- 사용자별 하루 리포트 생성 시도 한도(기본 5회)가 있습니다. 캐시 재사용은 차감되지 않습니다.
- 실제 AI 결과는 모델 키 `gemini-3.5-flash-lite-monthly-v1`로 저장되어 스텁 결과(`partner-stub-local-v1`)와 캐시가 분리됩니다.
- 같은 통계라도 생성할 때마다 문장 표현은 조금씩 달라질 수 있습니다.

## 결과 기록

| 날짜 | 실행자 | 결과 | 비고 |
|---|---|---|---|
| | | | |

로그를 공유할 때는 개인정보·설정 값이 없는지 확인합니다.
