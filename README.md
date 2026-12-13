# 원유석 · Youseok Weon

서강대학교에서 경제학과 융합소프트웨어를 전공하고, 현재 동 대학원 경제학과 석사과정에서 Financial Econometrics를 중심으로 연구하고 있습니다.

비정형 데이터 및 머신러닝을 활용한 투자 전략 개발, 실증 자산가격 결정, 포트폴리오 최적화에 관심을 두고 있으며, 퀀트 리서치부터 전략의 실제 운용을 위한 트레이딩 시스템 개발까지 다루고 있습니다.

현재 서강대학교 퀀트금융학회 [QUANTIFI](https://quantifisogang.imweb.me/) 총괄회장 및 WorldQuant BRAIN Consultant로 활동하고 있습니다.

### Research Interests

- **Empirical Asset Pricing** — Factor Investing, Cross-sectional Return Prediction
- **Financial Econometrics** — Financial Time Series, Bayesian Inference
- **Machine Learning in Finance** — Return Prediction, Portfolio Optimization
- **Alternative Data & NLP** — Financial News, Investor Trading Flows
- **Market Microstructure & Systematic Trading** — Execution Modeling, Trading Systems

### Projects

- **[news-overnight-live](https://github.com/1Useok/news-overnight-live)** · News-based Alpha & Automated Trading

  기업 뉴스 텍스트 기반 Overnight 투자 전략 연구 및 자동매매 시스템 개발. 2017~2026년 2,386거래일을 대상으로 체결 제약 및 거래비용을 반영한 백테스트에서 일평균 수익률 +12.5bp(t-statistic 6.5)를 기록. 전 거래에 1틱의 추가 불리한 체결을 가정할 경우 −7.7bp. 주문 상태 복구, 응답 유실, 중복·역순 통보 등 969개 테스트를 통한 시스템 검증. 2026년 12월 14일부터 모의 운용 예정.

- **[quant-research-portfolio](https://github.com/1Useok/quant-research-portfolio)** · Quantitative Research

  뉴스 텍스트, 기관 수급, 공적분, JKP 기업 특성 기반 머신러닝, 포트폴리오 최적화 등 14개 퀀트 연구 프로젝트. 이 중 7개 프로젝트는 합성 데이터를 활용한 재현 환경 및 CI 검증 체계 구축.

- **[system-trading](https://github.com/1Useok/system-trading)** · Systematic Trading & OMS

  KIS Open API 기반 KOSPI200 선물 이벤트 드리븐 트레이딩 시스템. 주문 관리(OMS), 시세·체결 데이터 경로 분리, WebSocket 재연결 및 상태 복구, Kill Switch 구현. 47개 테스트를 통한 시스템 검증.

- **[oms-hotpath-bench](https://github.com/1Useok/oms-hotpath-bench)** · Low-latency Trading Infrastructure

  C++20 기반 주문 처리 및 매칭 엔진의 메모리·캐시 최적화 연구. 10개 벤치마크 실험을 통해 주문 메시지 처리 지연 154ns → 29.8ns, 매칭 엔진 처리 지연 457ns → 36.1ns로 단축. 최적화의 한계 및 성능 저하 사례도 함께 기록.

  Related: [order-latency-bench](https://github.com/1Useok/order-latency-bench) — Python 및 C++ 기반 주문 처리 경로의 구간별 지연 측정.

### Experience

| 기간 | 소속 | 역할 |
|---|---|---|
| 2026.07 – Present | WorldQuant | BRAIN Consultant · Alpha Research & Development |
| 2025.01 – 2025.02 | PwC Consulting · Financial Services | Research Assistant |
| 2024.07 – 2024.12 | CORE16 | Quantitative Research Intern · Asset Allocation & ETF Strategy Development |
| 2023.08 – 2024.02 | 신한자산운용 글로벌대체투자본부 | 글로벌 재간접 펀드 운용 지원 |
| 2023.07 | 대신증권 장기전략리서치부 | Research Assistant |

### Leadership

**[QUANTIFI](https://quantifisogang.imweb.me/) — 서강대학교 퀀트금융학회 3대 회장 · 총괄회장**

1기 학회원 (2023.09 – Present) · 3대 회장 (2025.07 – 2026.07) · 총괄회장 (2026.08 – Present)

- 퀀트 투자 전략 연구 및 프로젝트 중심의 학회 커리큘럼 기획·운영
- 경제·금융 이론, 통계적 방법론 및 백테스트에 기반한 투자 전략 연구 지도
- 금융권 현직자 네트워킹 및 외부 전문가 초청 세션 운영
- 금융회사와의 산학협력 및 자산운용사 대상 투자 전략 제안

### Education

- **서강대학교 일반대학원** — M.A. in Economics (2026.03 – Present)
- **서강대학교** — Economics & Convergence Software (2019.03 – 2026.02)

### Honors & Awards

- WorldQuant International Quant Championship 2026 — 국가대표 선발전 진출 (Korea Top 7, Global Top 96)
- DB보험금융공모전 입선

### Technical Skills

- **Languages:** Python, C++20
- **Quantitative Research:** pandas, NumPy, scikit-learn, LightGBM, XGBoost
- **Trading Infrastructure:** asyncio, WebSocket, SQLite
- **Development & Testing:** Git, GitHub Actions

### Contact

wys0225@sogang.ac.kr
cca1975@naver.com
