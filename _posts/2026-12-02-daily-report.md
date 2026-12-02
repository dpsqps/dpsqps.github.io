---
layout: single
title: "📊 AI 일간보고서 — 2026년 12월 02일"
date: 2026-12-02 09:05:00 +0900
categories:
  - 일간보고서
tags:
  - "AWS리인벤트"
  - "오픈웨이트"
  - "에이전트거버넌스"
  - "AI자금조달"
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

> **2026년 12월 02일 AI 트렌드 종합 요약** — 오늘 하루 AI 업계의 핵심 소식을 정리했습니다.

## 2026년 12월 02일 AI 일간보고서

## 오늘의 핵심 요약

12월 1일(현지시간) AWS 리인벤트 기조연설이 하루 뉴스를 사실상 이끌었습니다. 아마존은 오픈웨이트 모델(Ergo), 에이전트 통제 도구(Greenlight·Context), 자체 칩 로드맵(트레이니엄4)을 한꺼번에 내놓았습니다. 모델에서 칩, 거버넌스까지 AI 스택 전체를 자사 클라우드 안에 갖추겠다는 의도가 드러난 발표였습니다. 같은 날 엔비디아도 오픈웨이트 모델군 Nemotron 4를 예고했습니다. 반면 오픈AI는 투자 유치 목표를 낮췄다는 보도가 나와, 프런티어 연구소의 자금 부담과 하이퍼스케일러의 공세가 대비를 이뤘습니다. 연구 쪽에서는 에이전트가 정보를 빠뜨리거나 되돌릴 수 없는 행동을 하는 약점을 수치로 보여 준 논문이 이어졌습니다.

## 주요 이슈 1: 미국 오픈웨이트의 반격, 아마존 Ergo와 엔비디아 Nemotron 4

아마존 Ergo는 전체 **1.1조** 매개변수에 활성 매개변수 **550억 개**인 MoE 모델입니다. 문맥 창은 **100만 토큰**이고, 베드록 가격은 입력 100만 토큰당 **1달러**, 출력 **3달러**입니다. 아마존 자체 벤치마크에서 DeepSWE **74.2**를 기록해 GPT-6 아스트라(71.2)를 앞섰지만, 키미 K3.1 프로(77.9)는 넘지 못했습니다. 눈여겨볼 대목은 성능보다 경제성입니다. 트레이니엄3에서 초당 **400토큰 이상**, 터보 모드 프리뷰에서는 초당 **2,200토큰**까지 낸다고 했습니다. 모델 경쟁력을 자사 칩 판매와 묶은 셈입니다. 다만 라이선스가 OSI 오픈소스가 아니고, 연매출 **2,000만 달러**를 넘는 모델 서비스 사업자는 별도 계약을 맺어야 합니다. '오픈'이라는 이름에도 상업 활용에는 제약이 있습니다. [VentureBeat](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips)

엔비디아는 같은 날 Nemotron 4를 울트라·슈퍼·라이트닝 **3종**으로 예고했습니다. 첫 출시는 **2027년 초** 슈퍼입니다. 매개변수와 벤치마크는 공개하지 않아 아직은 로드맵 단계입니다. 그래도 칩을 파는 두 회사가 모두 오픈웨이트 모델을 내세웠다는 점은 분명한 흐름입니다. 모델을 무료에 가깝게 풀고, 그 모델이 잘 돌아가는 하드웨어와 클라우드에서 수익을 내겠다는 전략입니다. [CNBC](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html)

## 주요 이슈 2: 에이전트 거버넌스의 제품화, 규칙은 모델 밖에서 강제한다

AWS Greenlight의 설계 원칙은 간단합니다. 규칙 검사를 모델 밖, 별도 샌드박스에서 실행합니다. "환불 **200달러** 초과는 승인 필요" 같은 규칙을 자연어로 써 두면, 에이전트가 프롬프트로 이를 '설득'해 넘어갈 수 없습니다. 정식 출시된 AWS Context는 에이전트에 업무 용어 정의를 공유해, BBVA의 정답 비율을 **54%에서 89%**로 끌어올렸다고 합니다. 베드록 스마트 라우팅은 비용을 **40~50%** 줄인다고 AWS는 밝혔습니다. [The Neuron](https://www.theneuron.ai/news/aws-wants-ai-agents-to-have-rules-they-cant-talk-their-way-around/) / [tbreak](https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/)

같은 날 공개된 연구도 이런 통제가 왜 필요한지 보여 줍니다. 'Seen Is Set in Stone' 논문에서 여러 상용 모델은 에피소드의 **4분의 1에서 4분의 3**에서 되돌릴 수 없는 함정 기록을 읽었습니다. MExAS 벤치마크에서는 최고 에이전트인 오퍼스 5.5도 전수 탐색 F1이 **64.4%**에 그쳤고, 코퍼스의 **50%**도 보지 않은 채 결과가 불완전하다는 사실을 밝히지 않는 사례가 나왔습니다. 에이전트가 스스로 한계를 알리지 못하는 이상, 기업은 바깥에서 규칙과 감사를 강제할 수밖에 없습니다. Greenlight 같은 제품이 나오는 배경입니다. [arXiv 2611.41883](https://arxiv.org/abs/2611.41883) / [arXiv 2611.41869](https://arxiv.org/abs/2611.41869)

## 주요 이슈 3: 칩 매출 250억 달러 vs 투자 목표 하향, 갈리는 자금 사정

AWS는 자체 칩 사업의 연간 매출 런레이트가 2026년 2분기 **250억 달러**를 넘었다고 처음 밝혔습니다. 트레이니엄4의 목표도 트레이니엄3 대비 연산 **6배**에서 **10배**로 높였습니다. 동시에 2027~2028년 엔비디아 GPU **200만 개** 추가 도입 계획을 내놔, 자체 칩과 엔비디아를 함께 키우는 전략을 이어 갔습니다. [tbreak](https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/)

반대편에는 오픈AI가 있습니다. FT를 인용한 IT之家 보도에 따르면 오픈AI는 투자 유치 목표를 기업가치 **1조 4,000억 달러**에 **300억 달러**에서, **1조 2,500억 달러**에 **200억 달러**로 낮췄습니다. 분기 영업손실은 약 **135억 달러**로 전해졌습니다. 이 수치는 FT 원문이 아닌 2차 보도로 확인한 것입니다. 인프라 기업은 칩과 클라우드에서 매출을 확인하고 있고, 모델 기업은 몸값을 낮춰 가며 자금을 모으고 있습니다. 자금 흐름이 갈리고 있다는 신호입니다. 한편 클라우드 백업 기업 Eon은 기업가치 **70억 달러**에 **2억 5,000만 달러**를 유치했습니다. 'AI용 데이터 인프라'라는 이름만 붙어도 투자가 몰리는 분위기를 보여 줍니다. [IT之家](https://www.ithome.com/1/035/056.htm) / [Unite.AI](https://www.unite.ai/eon-raises-250m-in-series-e-funding-at-7b-post-money-valuation/)

## 주요 이슈 4: 국내, '모두의 AI' 15일 출시 확정

정부의 대국민 무료 AI 서비스 '모두의 AI'가 **12월 15일** 출시로 확정됐습니다. SK텔레콤·카카오·KT가 이끄는 **3개 컨소시엄**이 국산 모델로 서비스를 내놓습니다. 배경훈 부총리는 해외 유료 AI의 **90% 이상** 성능이라고 말했지만, 이를 뒷받침하는 독립 검증은 아직 나오지 않았습니다. 같은 날 아마존이 1.1조 매개변수 모델을 입력 100만 토큰당 1달러에 풀었습니다. 국산 모델 기반 공공 서비스가 이런 글로벌 오픈웨이트 모델과 비교해 어떤 성능과 비용을 보일지가 출시 이후 가장 중요한 평가 기준이 될 것입니다. [아시아경제](https://view.asiae.co.kr/article/2026120209433814168)

## 오늘의 시사점

첫째, 오픈웨이트 경쟁의 주도권이 칩을 가진 기업으로 넘어가고 있습니다. 아마존과 엔비디아 모두 모델 자체보다 그 모델이 돌아가는 하드웨어에서 수익을 노립니다. 오픈웨이트 모델은 이제 하드웨어를 파는 수단이 되고 있습니다. 앞으로 모델을 비교할 때는 벤치마크 점수만큼 '어떤 칩에서 토큰당 얼마인가'가 중요해질 것입니다.

둘째, 에이전트 신뢰성 문제는 모델 성능을 올리는 것만으로 풀리지 않습니다. 연구는 에이전트가 정보를 빠뜨리고, 되돌릴 수 없는 정보를 보고, 그 사실을 알리지 않는다는 점을 수치로 보여 줬습니다. 클라우드 기업은 모델 밖에서 규칙을 강제하는 도구로 대응하고 있습니다. 기업이 에이전트를 도입할 때 고를 기준도 '가장 똑똑한 모델'에서 '통제 가능한 실행 환경'으로 옮겨 갈 것입니다.

셋째, 자금 흐름이 인프라 쪽으로 쏠리고 있습니다. 칩 매출 250억 달러와 오픈AI의 목표 하향이 같은 날 나온 것은 우연이 아닙니다. 수익을 증명한 곳에 돈이 몰리고, 수익을 약속하는 곳은 몸값을 조정하는 국면입니다.

[VentureBeat](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips) / [tbreak](https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/) / [IT之家](https://www.ithome.com/1/035/056.htm)

---

## 📎 참고 자료

1. [VentureBeat — Amazon debuts open weights AI model Ergo](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips)
2. [CNBC — Nvidia announces Nemotron 4 open models](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html)
3. [The Neuron — AWS wants AI agents to have rules they can't talk their way around](https://www.theneuron.ai/news/aws-wants-ai-agents-to-have-rules-they-cant-talk-their-way-around/)
4. [tbreak — AWS re:Invent 2026: Key announcements from Matt Garman's keynote](https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/)
5. [arXiv 2611.41883 — Seen Is Set in Stone](https://arxiv.org/abs/2611.41883)
6. [arXiv 2611.41869 — MExAS](https://arxiv.org/abs/2611.41869)
7. [IT之家 — FT 인용 오픈AI 투자 유치 보도](https://www.ithome.com/1/035/056.htm)
8. [Unite.AI — Eon raises $250M in Series E](https://www.unite.ai/eon-raises-250m-in-series-e-funding-at-7b-post-money-valuation/)
9. [아시아경제 — '모두의 AI' 15일 출시](https://view.asiae.co.kr/article/2026120209433814168)
