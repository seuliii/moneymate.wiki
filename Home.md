# MoneyMate AI 프로젝트 Wiki

갱신일: 2026-10-03. 두 개발자가 기획·개발 현황·AI 분석 계약을 공유하는 공간입니다.

## 문서 안내

- [기획안](https://github.com/seuliii/moneymate/wiki/기획안): 서비스 범위, 통계 규칙, 역할 분담과 개발 단계.
- [개발 현황](https://github.com/seuliii/moneymate/wiki/개발-현황): 완료 기능, 브랜치/PR, 검증 결과와 남은 작업.
- [AI 분석 연동 안내](https://github.com/seuliii/moneymate/wiki/AI-분석-연동-안내): 파트너 계약 설명서, 요청/응답 JSON과 연동 확인 사항.
- [파트너 분석 서비스](https://github.com/seuliii/moneymate/wiki/파트너-분석-서비스): Python 분석 API 작업 단계, 구현 내용, 실행·검증 결과와 합의 필요 사항.
- [실제 AI 통합 테스트](https://github.com/seuliii/moneymate/wiki/실제-AI-통합-테스트): C# 웹과 Python 분석 서비스를 Gemini로 함께 실행하는 방법과 확인할 점.

## 현재 상태

회원 인증, 거래 관리, 월별 통계, 모의 소비 리포트와 파트너 HTTP 연결 준비가 완료되어 [dev 브랜치](https://github.com/seuliii/moneymate/tree/dev)에 반영되었습니다. 파트너 FastAPI 스텁은 별도 브랜치에 준비되어 있으며 C# 연결 검증, 실제 LLM 구현과 배포는 남아 있습니다. 웹 개발 5단계 완료는 실제 AI 연동 완료를 뜻하지 않습니다.

[로컬 실행 설명서](https://github.com/seuliii/moneymate/blob/dev/README.md)를 따라 각자의 개발 환경을 준비합니다. 비밀번호와 API 키는 GitHub에 올리지 않습니다.
