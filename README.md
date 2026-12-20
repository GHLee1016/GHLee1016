# 이건희

검증을 먼저 설계하는 데이터 지원자입니다. 미사용 표본 평가, 누수 차단,
사람 간 일치도 측정으로 낙관적인 수치를 걸러 낸 프로젝트를 해왔습니다.

성균관대학교 독어독문학과 · 데이터사이언스융합전공 · 문헌정보학과 (2027.08 졸업 예정)
SQLD · ADsP · AWS Certified AI Practitioner · AZ-900

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 대표 프로젝트

- [상품 사진 소비기한 OCR](https://github.com/GHLee1016/itda3-dscover-capybara)
  GPU 없는 CPU 환경에서 소비기한 추출. 미사용 표본 248장 필드 정확도 92.3%, 오탐 0건.
  내 역할: 선행 연구 조사, 방법 제안, 4 vCPU 속도 측정, 본선 Q&A.
- [FINTEL](https://github.com/GHLee1016/FINTEL)
  3개 시장 실현변동성 예측, 전통 금융모형·ML·DL·앙상블 비교. 팀 결과로 평온기 앙상블 평균 QLIKE 0.0165, GARCH 0.1526.
  내 역할: ML 모형(Elastic Net·XGBoost)과 DL 모형(1D-CNN·TCN) 구현·평가, 데이터셋 구조화.
- [청약 유튜브 댓글 분류](https://github.com/GHLee1016/Cheongyak_analyze)
  댓글 1,045개를 LLM으로 분류하고 Cohen's κ로 검증 (태도 κ 0.59).
  내 역할: 수집, LLM 분류, Supabase 적재, 대시보드까지 전 과정 구현.
- [TickerTaka](https://github.com/TickerTaka/TickerTaka-backend)
  LangGraph 멀티에이전트 종목 토론과 RAG 근거 검색, RAGAS 골든셋 10건 평가(요약 faithfulness 평균 0.99).
  내 역할: 멀티에이전트 구축, RAGAS 평가.
- [CNT3054-TEAM2](https://github.com/GHLee1016/CNT3054-TEAM2)
  플롯 중심성이 인물 역할의 대사 주제를 바꾸는가. Cornell 영화 대사 574편을 BERTopic으로 분석하고, 가설은 판정 불가로 결론.
  LLM 역할 점수를 더하면 역할 분류 macro-F1이 0.569에서 0.625로 상승, 사람 검수 κ 0.48~0.57 (수업 기말 팀 프로젝트).
  내 역할: 분석 구현 (발표와 보고서는 팀원 담당).

## 데이터베이스 관련 프로젝트

- [DBDBDIB](https://github.com/GHLee1016/DBDBDIB)
  학회 리크루팅 지원자 관리 시스템. Flask REST API와 Supabase PostgreSQL, Next.js 어드민.
  내 역할: 구현 (발표와 보고서는 팀원 담당).
- [Lesen für Studenten](https://github.com/GHLee1016/Lesen-Fuer-Studenten)
  웹캠 시선으로 독일어 읽기 과정을 보여 주는 읽기 연습 도구. FastAPI, Supabase Postgres, Playwright E2E.
  수업 팀 프로젝트로 시작해 이후 혼자 재설계: 서버 시선 추정 제거, 체류 시간 기반 점수, 메모리 저장을 Postgres로 교체, 테스트 자동화(pytest 58개).
  내 역할: 수업에서는 구현(발표와 보고서는 팀원 담당), 재설계는 단독.

## 관심 직무

데이터 분석가, 데이터 엔지니어, 데이터베이스관리자
