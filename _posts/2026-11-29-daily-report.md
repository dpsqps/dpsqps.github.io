---
layout: single
title: "📊 AI 일간보고서 — 2026년 11월 29일"
date: 2026-11-29 09:05:00 +0900
categories:
  - 일간보고서
tags:
  - "AI인프라"
  - "자금조달"
  - "OpenAI"
  - "애플"
  - "AI에이전트"
  - "신뢰성평가"
  - "2026"
author_profile: false
read_time: true
toc: true
toc_label: "목차"
toc_sticky: true
header:
  overlay_image: "https://picsum.photos/seed/daily-ai-report/1600/500"
  overlay_filter: "0.6"
---

> **2026년 11월 29일 AI 트렌드 종합 요약** — 오늘 하루 AI 업계의 핵심 소식을 정리했습니다.

## 2026년 11월 29일 AI 일간보고서

## 오늘의 핵심 요약

주말 사이 나온 소식들은 AI 경쟁의 제약이 모델 성능 밖으로 옮겨가고 있음을 보여줍니다. 데이터센터는 GPU보다 돈이 부족하고, 하드웨어 경쟁은 부품 공급업체를 둘러싼 소송으로 번졌습니다. 에이전트는 휴대폰을 직접 조작하는 단계로 가고 있지만, 같은 작업을 매번 맞히는 신뢰성은 아직 따라오지 못하고 있습니다. 오늘 보고서는 자금, 공급망, 에이전트 권한, 신뢰성 네 가지 축으로 정리했습니다.

## 주요 이슈 1: AI 인프라의 병목은 이제 GPU가 아니라 자금조달

미래에셋증권 리포트(아시아경제 11월 29일 보도)는 AI 데이터센터의 현금 흐름 구조에 주목합니다. GPU 주문, 전력 인입, 설치·검수에는 돈이 먼저 나가고 매출은 서비스가 시작된 뒤에야 들어옵니다. 리포트가 인용한 연준 자료에 따르면 첨단 컴퓨팅 관련 부채 발행은 2023년 1,300억 달러에서 2026년 1~10월 6,800억 달러 이상으로 늘었고, 비금융 투자등급 회사채 발행에서 차지하는 비중은 6% 미만에서 31%로 커졌습니다.

회사별로 보면 위험이 어디에 몰려 있는지 드러납니다. 내년 자금 부족 추정액은 xAI 1,404억 달러로 하이퍼스케일러 4사 합계(1,220억 달러)보다 많습니다. 설비투자 중 외부조달 비중은 네오클라우드 60%, xAI 53%인 반면 하이퍼스케일러는 11%입니다. 코어위브는 1~9월 영업현금흐름 56억 달러로 투자 지출 247억 달러의 23%만 메웠습니다. 미국에서 올해 약 16GW 가동이 계획됐지만 실제 착공은 약 5GW이고, 프로젝트의 30~40%가 3~6개월 늦어지면 약 3,050억 달러의 설비투자가 묶일 수 있다는 추정도 나왔습니다. 자체 현금으로 버틸 수 있는 빅테크와 채권·대출에 기대는 신생 사업자 사이의 격차가 내년 '옥석 가리기'의 기준이 될 가능성이 큽니다. [아시아경제](https://view.asiae.co.kr/article/2026112708582574264)

## 주요 이슈 2: 하드웨어 경쟁이 공급망 소송으로 번지다

OpenAI는 11월 27일 애플을 상대로 반소를 제기했습니다. 애플이 올여름 낸 영업비밀 소송에 맞서, 애플이 공급업체에 OpenAI와 거래하지 말라고 불법적으로 압박하고 과도한 고용 제한을 걸었다고 주장했습니다(TechCrunch 11월 28일). 애플은 "본안을 흐리려는 뻔한 시도"라고 반박했습니다. OpenAI가 2025년 64억 달러에 인수한 조니 아이브의 'io'를 중심으로 자체 기기를 준비하면서, 아이폰 공급망과 겹치는 부품·가공업체를 누가 확보하느냐가 쟁점이 됐습니다. [TechCrunch](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) / [The Decoder](https://the-decoder.com/openai-countersues-apple-over-trade-secret-theft-and-alleged-coercion-of-shared-suppliers/)

이 다툼은 이슈 1과 이어집니다. 모델 회사가 기기까지 직접 만들면서 데이터센터 자금에 더해 생산 능력도 확보해야 하는 상황이 됐습니다. 전용 부품이나 가공 공정을 쓸 수 있느냐가 GPU 확보만큼 중요해지고 있습니다.

## 주요 이슈 3: 에이전트가 손에 넣으려는 권한, 그리고 아직 부족한 반복 신뢰성

ChatGPT 안드로이드 앱 1.2026.328 버전 코드에서 전화 걸기, 통화 기록·연락처 조회, 문자 읽기·발송, 화면 읽기 권한 문구가 발견됐습니다(Digital Trends 11월 28일). 'allowedWhileLocked' 같은 항목으로 보아 잠금 상태에서도 일부 기능이 작동할 수 있고, 9월 공개된 상시 에이전트 'Dots'가 이를 맡을 것으로 보입니다. 아직 출시가 확정되지 않은 분석 결과입니다. [Digital Trends](https://www.digitaltrends.com/computing/chatgpt-on-android-is-apparently-learning-to-call-text-and-read-your-screen/)

같은 날 구글 딥마인드의 'Humanity's First Exam'은 이런 권한을 맡기기 전에 필요한 질문을 던졌습니다. 18개 모델을 시험한 결과, 상위 모델들은 거의 모든 과제 유형을 한 번은 풀었지만 반복과 변형을 모두 통과한 모델은 없었습니다. GPT-6.2 Astra도 16회 연속 정답 요구에서 흔들렸고, 오류의 73%가 시각 인지에서 나왔습니다(The Decoder 11월 28일). 화면을 읽고 대신 문자를 보내는 에이전트에게 가장 중요한 능력이 시각 인지라는 점을 생각하면, 권한 확대와 신뢰성 사이의 간극이 분명하게 드러납니다. [The Decoder](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/)

## 주요 이슈 4: 많이 만드는 것보다 검증하는 것이 어렵다

수학자 테렌스 타오는 AI가 사람과 함께 수천 개 문제를 체계적으로 공략하는 '빅 매스' 시대를 열 것이라면서도, 빅테크가 내놓는 AI 증명은 최소한의 정리만 거친 '독성 폐기물'이라고 비판했습니다(The Decoder 11월 28일). 그가 기대하는 AI의 역할은 완성된 증명이 아니라 사람이 다듬을 수 있는 '첫 번째 엉성한 풀이'입니다. 생성 속도가 빨라질수록 검증하는 사람의 부담이 커진다는 지적으로, 딥마인드의 반복 신뢰성 평가와 같은 맥락입니다. [The Decoder](https://the-decoder.com/terence-tao-sees-ai-ushering-in-big-math-but-calls-major-tech-firms-proofs-toxic-waste/)

모델 쪽에서는 일본 사카나AI가 자체 파운데이션 모델 '사와라'를 이달 착수해 2027년 초 소형 버전을 공개하겠다고 밝혔습니다(TechCrunch 11월 28일). 오픈웨이트 모델 미세조정(Namazu)에서 자체 사전학습으로 넘어가는 결정은, 이슈 1에서 본 연산·자금 부담을 감수하겠다는 뜻이기도 합니다. [TechCrunch](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)

## 오늘의 시사점

네 이슈 모두 AI 경쟁의 비용이 모델 연구실 밖에서 커지고 있다는 점을 가리킵니다. 첫째, 인프라는 GPU보다 돈이 먼저 부족해지고 있습니다. 외부조달 비중이 50~60%인 사업자와 11%인 사업자는 같은 금리 환경에서 전혀 다른 위험을 집니다. 둘째, 기기와 공급망이 새로운 전선이 됐습니다. OpenAI와 애플의 다툼은 부품 공급업체와의 관계가 진입장벽으로 쓰일 수 있음을 보여줍니다. 셋째, 에이전트에게 주는 권한은 빠르게 늘고 있지만 '16번 연속 정답' 같은 반복 신뢰성은 아직 최상위 모델도 넘지 못했습니다.

실무에서는 에이전트 도입을 검토할 때 한 번의 데모 성공보다 같은 작업을 수십 번 반복했을 때의 실패율을 확인하고, 잠금 화면이나 문자 발송처럼 되돌리기 어려운 권한은 단계적으로 여는 것이 바람직합니다. AI가 만든 결과물을 검증할 사람과 시간을 먼저 확보하는 조직이 생성 속도의 이점을 실제 성과로 바꿀 수 있습니다.

[아시아경제](https://view.asiae.co.kr/article/2026112708582574264) / [TechCrunch](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) / [The Decoder](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/)

---

## 📎 참고 자료

1. [아시아경제 — AI 투자, 기업이 버틸까…"내년 옥석 가리는 한 해"](https://view.asiae.co.kr/article/2026112708582574264)
2. [TechCrunch — OpenAI's new countersuit accuses Apple of 'unlawfully pressuring vendors'](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)
3. [The Decoder — OpenAI countersues Apple over trade secret theft and alleged coercion of shared suppliers](https://the-decoder.com/openai-countersues-apple-over-trade-secret-theft-and-alleged-coercion-of-shared-suppliers/)
4. [Digital Trends — ChatGPT on Android looks ready to move from chatting to doing things for you](https://www.digitaltrends.com/computing/chatgpt-on-android-is-apparently-learning-to-call-text-and-read-your-screen/)
5. [The Decoder — Google Deepmind's "Humanity's First Exam" shows top AI models still fail simple everyday tasks under repeated runs](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/)
6. [The Decoder — Terence Tao sees AI ushering in "Big Math," but calls major tech firms' proofs "toxic waste"](https://the-decoder.com/terence-tao-sees-ai-ushering-in-big-math-but-calls-major-tech-firms-proofs-toxic-waste/)
7. [TechCrunch — Sakana AI's CEO says its homegrown models are about more than Japan's national security](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)
