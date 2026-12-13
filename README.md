## 원유석 · Youseok Weon

데이터에서 가격이 만들어지는 과정을 연구하고, 그 결과를 **체결 가정까지 검증한 뒤 매일 도는 주문 시스템**으로 옮기는 퀀트 리서처입니다.
서강대학교 일반대학원 경제학과 석사과정이며, 서강대학교 퀀트금융학회 [QUANTIFI](https://quantifisogang.imweb.me/) 회장을 맡고 있습니다.

### Research

- **기업 뉴스 전후의 가격 발견** · 한국 경제신문 기사 1,228만 건을 기업 단위로 매핑하고 중복을 걸러 점수화한 뒤, 투자 주체별 수급과 분 단위 가격 경로를 따라갔습니다. 전문기관은 기사 공개 전에 뉴스 방향으로 먼저 사고, 공개 뒤에는 종가에서 다음 날 시가 사이에 더 오른 가격이 장중에 되돌려집니다. 지도교수와 공동 연구로 진행하고 있습니다.
- **백테스트 가정의 검증** · 수익률보다 전략이 깨지는 조건을 먼저 봅니다. 체결 수량 상한과 호가 단위, 장기 백테스트의 운용 규모 가정, 여러 장부를 겹쳐 운용할 때의 수익률 합산 방식처럼 결과를 바꾸는 가정을 따로 떼어 확인합니다.

### Projects

- **[news-overnight-live](https://github.com/1Useok/news-overnight-live)** · 전략 연구에서 운용까지  
  장중 기업 뉴스에 점수를 매겨 종가 단일가에 사고 다음 거래일 시가 단일가에 파는 전략과, 이를 매일 자동으로 돌리는 주문 시스템. 2017~2026년 2,386거래일 백테스트에서 체결 제약과 비용을 넣고 하루 평균 +12.5bp(t 6.5), 모든 거래가 한 호가씩 불리하게 체결되면 −7.7bp. 주문 중 재시작, 응답 유실, 중복·역순 통보를 재현한 시험 969개. 2026-12-14부터 모의 운용 기록을 날짜별로 남깁니다
- **[system-trading](https://github.com/1Useok/system-trading)** · 주문·체결 시스템  
  KIS Open API 기반 KOSPI200 선물 이벤트 드리븐 트레이딩 시스템. 시세와 체결 통보의 경로 분리, 주문 관리(OMS), WebSocket 재연결과 상태 복구, 킬 스위치, 테스트 47개
- **[quant-research-portfolio](https://github.com/1Useok/quant-research-portfolio)** · 퀀트 리서치  
  뉴스 텍스트, 기관 수급, 공적분, JKP 기업특성 ML(월별 롱숏에서 일별 슬리브 리밸런싱까지), Portfolio-ML 등 14개 연구. 7개는 합성 데이터로 바로 실행되고 CI로 검증
- **[oms-hotpath-bench](https://github.com/1Useok/oms-hotpath-bench)** · 저지연 C++  
  같은 일을 하는 OMS 코드가 메모리·캐시 사용 방식에 따라 얼마나 달라지는지 실험 10개로 측정(C++20). 주문 경로 메시지 1건 154ns → 29.8ns, 매칭 엔진 457ns → 36.1ns. 최적화한 쪽이 진 결과도 그대로 기록. 앞선 측정은 [order-latency-bench](https://github.com/1Useok/order-latency-bench)(Python과 C++ 주문 경로의 구간별 지연)

### Experience

| 기간 | 소속 | 역할 |
|---|---|---|
| 2026.07 – 현재 | WorldQuant | BRAIN Consultant · 알파 전략 연구 및 개발 |
| 2025.01 – 2025.02 | PwC Financial Services | 프로젝트 RA |
| 2024.07 – 2024.12 | CORE16 자산배분전략팀 | 자산배분 전략 개발 및 검증 |
| 2023.08 – 2024.02 | 신한자산운용 글로벌대체투자본부 | 글로벌 재간접 펀드 운용 지원 |
| 2023.07 | 대신증권 장기전략리서치부 | RA |

### Leadership

- **서강대학교 퀀트금융학회 [QUANTIFI](https://quantifisogang.imweb.me/) 3대 회장** (2025.08 – 현재), 1기 학회원 (2023 – )  
  2023년에 설립된 경제대학 소속 학회로, 퀀트 투자전략 연구와 백테스트·성과 분석 프로젝트를 진행합니다. 학회원이 자신의 전략 가설과 수리적 근거를 직접 설명하도록 커리큘럼을 발표 중심으로 개편했고, 현직자 교류와 자산운용사 대상 전략 제안을 이어 왔습니다

### Education & Awards

- 서강대학교 일반대학원 경제학과 석사과정 (2026.03 – )
- 서강대학교 경제학 · 융합소프트웨어 학사 (2019.03 – 2026.02)
- IQC 2026 국가대표 선발전 진출 (국내 TOP7, 글로벌 TOP 61)
- DB보험금융공모전 입선

### Stack

Python · C++20 · pandas · NumPy · scikit-learn · LightGBM · XGBoost · SQLite · asyncio · WebSocket · GitHub Actions

### Contact

wys0225@sogang.ac.kr
