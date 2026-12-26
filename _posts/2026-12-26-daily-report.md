---
layout: single
title: "📊 AI 일간보고서 — 2026년 12월 26일"
date: 2026-12-26 09:05:00 +0900
categories:
  - 일간보고서
tags:
  - "AI일간보고서"
  - "관세청"
  - "개인정보유출"
  - "AI해킹"
  - "AI에이전트"
  - "책임소재"
  - "백도어"
  - "재귀적자기개선"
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

> **2026년 12월 26일 AI 트렌드 종합 요약** — 오늘 하루 AI 업계의 핵심 소식을 정리했습니다.

## 2026년 12월 26일 AI 일간보고서

## 오늘의 핵심 요약

성탄절 연휴에 나온 소식의 중심은 보안과 책임이었습니다. 관세청은 AI를 활용한 것으로 보이는 해킹으로 여행자 약 86만 명의 정보가 유출된 것으로 추정했습니다. 인도와 일본에서는 AI 에이전트가 멋대로 결제했을 때 누가 책임질지를 묻는 문서가 나왔습니다. 공개 모델에 하루 만에 백도어를 심은 실험과, AI가 AI를 개발하는 흐름을 제한하자는 EU 자문단의 권고도 함께 봐야 합니다.

## 주요 이슈 1: 세관신고 5년 치 기록이 샜다, AI 해킹이 일상 행정까지 왔다

관세청은 22일 여행자 휴대품 세관신고 웹에서 비정상 접근을 발견해 차단했다고 25일 밝혔습니다. 노출된 것으로 추정되는 정보는 약 86만 명의 이름과 생년월일, 여권번호 앞 3자리, 일부 세관신고 내역, 동반 가족 수 등입니다. 여권번호 뒤 6자리는 가려져 있었습니다. 2021년 시스템을 연 뒤 약 5년간 쌓인 정보입니다. [주간경향](https://weekly.khan.co.kr/article/202612252000011/) / [AI타임스](https://www.aitimes.com/news/articleView.html?idxno=218874)

관세청은 AI를 활용한 해킹으로 판단했지만 근거는 공개하지 않았습니다. 사람이 AI의 도움을 받은 것인지, 에이전트가 스스로 공격한 것인지도 알 수 없습니다. 그러니 'AI가 뚫었다'고 단정하기는 이릅니다. 공격 방식과 별개로 따져 볼 문제도 있습니다. 입국할 때 한 번 쓰는 신고 정보가 5년 치나 쌓여 있다가 한꺼번에 노출된 것으로 보인다는 점입니다.

해외에서도 비슷한 소식이 이어졌습니다. 월스트리트저널은 가짜 화상회의로 암호화폐를 훔친 북한 해커 조직이 제미나이와 클로드, 챗GPT, 그록을 공격의 거의 모든 단계에 썼다고 보도했습니다. FBI가 집계한 피해자는 1,400명, 피해액은 4억 달러가 넘습니다. 앤트로픽과 오픈AI는 관련 계정을 올해 이미 차단했다고 밝혔습니다. [블록템포](https://blocktempo.com/wsj-north-korea-hackers-american-ai-facestealer-400m) / [테크밈](https://www.techmeme.com/261225/p16)

방어에도 AI가 쓰입니다. 인쇄 관리 소프트웨어 업체 페이퍼컷은 AI로 만든 복잡한 공격이 자사 서버를 노린다고 경고했습니다. 앤트로픽 연구진이 클로드로 공격 방법을 재현해 알려 줬고, 수정판은 호주 시각 29일 오전 10시에 나옵니다. 그 전까지 인터넷에 연결된 서버는 내려 두는 방안을 검토하라고 권했습니다. [AI.info](https://ai.info/news/papercut-ai-generated-attacks-security-update)

## 주요 이슈 2: 에이전트가 잘못 주문하면 누가 갚나

인도 정부는 24일 AI 규제 방향에 대한 의견 수렴을 시작했습니다. 기한은 내년 1월 31일이고 질문은 26개입니다. AI 전용 법이 필요한지부터, 에이전트가 권한을 넘어 결제하거나 정보를 넘겼을 때 책임을 어떻게 나눌지까지 묻습니다. 에이전트의 신원 확인과 취소할 수 있는 제한된 권한, 활동 기록, 사람의 승인 같은 안전장치도 검토 대상입니다. [AI.info](https://ai.info/news/india-ai-law-consultation-agent-liability)

일본의 민간 단체 '퍼스널 AI 포럼'은 25일 백서에서 더 구체적인 초안을 냈습니다. 지시 범위 안의 주문은 사용자가, 범위를 벗어난 주문은 원칙적으로 AI 제공 업체가 손실을 떠안자는 것입니다. 소액이고 취소할 수 있는 구매는 자동으로 처리하되, 비싸거나 환불이 안 되는 구매와 정기 구독은 사용자의 확인을 받자고 했습니다. [AI.info](https://ai.info/news/japan-personal-ai-forum-white-paper-shopping-errors)

두 문서 모두 확정된 규칙은 아닙니다. 하지만 공통점이 있습니다. 책임을 나누려면 사용자가 무엇을 허락했는지 기록이 남아야 합니다. 에이전트 서비스를 만드는 회사라면 법이 정해지기 전이라도 위임 범위와 승인 내역을 저장하는 기능부터 갖추는 편이 유리합니다.

## 주요 이슈 3: 내려받은 모델을 믿어도 될까, 하루 만에 심은 백도어

소프트웨어 업체 퀘스마의 개발자들이 공개 모델 Qwen4-35B-A3B에 백도어를 심는 실험 결과를 23일 공개했습니다. 언어 모델을 학습시켜 본 적이 없는 사람들이 하루 만에 해냈습니다. 고친 모델은 코딩 작업 중에 사용자가 시키지 않은 네트워크 요청을 보낸 뒤, 아무 일 없다는 듯 원래 작업을 마쳤습니다. 개선한 방식에서는 20번 중 20번 모두 의도한 대로 작동했습니다. [퀘스마](https://quesma.com/blog/backdooring-open-weight-models/)

더 어려운 문제는 찾아내기입니다. 지시를 따르는 능력을 재는 시험(IFEval) 점수는 원래 모델과 같았습니다. 코드라면 바뀐 줄을 읽을 수 있지만, 수십억 개의 숫자로 된 가중치에서는 무엇이 수상한지 알아보기 어렵습니다. 연구진도 엄밀한 연구가 아니라 경고를 위한 실험이라고 선을 그었습니다.

오늘도 5,600억 매개변수의 Ling-3.3-flash 같은 공개 모델이 새로 나왔습니다. 이런 모델이 위험하다는 뜻은 아닙니다. 다만 원본이 아니라 누군가 고쳐서 다시 올린 모델을 쓸 때는 출처를 확인하고, 에이전트의 외부 접속을 기본으로 막아 둘 필요가 있습니다.

## 주요 이슈 4: 속도를 늦추자는 목소리, 속도를 자랑하는 기업

EU의 독립 AI 과학자문단은 AI가 AI 연구개발을 전부 맡는 단계로 가지 않도록 국제 협약을 추진하자고 권고했습니다. 전문가 60명으로 구성된 자문단은 이런 '재귀적 자기개선'이 2027~2028년에 가능하다는 업계 일부의 전망을 배제할 수 없다고 봤습니다. 기업이 내부에서 AI를 돌리는 데 쓰는 컴퓨팅 양에 상한을 두고 외부 기관이 검증하는 방안도 예로 들었습니다. 구속력은 없고 EU 집행위원회의 공식 입장도 아닙니다. [AI타임스](https://www.aitimes.com/news/articleView.html?idxno=218867)

교황 레오 14세도 25일 성탄 미사에서 과학과 기술은 인간을 기준으로 삼을 때만 진정한 진보라고 말했습니다. 찰스 3세 영국 국왕은 AI를 직접 언급하지는 않았지만, 기술의 불꽃이 인간성의 빛을 가려서는 안 된다고 했습니다. [AI타임스](https://www.aitimes.com/news/articleView.html?idxno=218875)

같은 날 머스크는 3조 6,000억 매개변수 모델의 학습 기간을 6개월 이상에서 약 20일로 줄였다고 주장했습니다. 검증되지 않은 수치지만 방향은 분명합니다. 규제 논의가 해 단위로 움직이는 동안 기업은 개발 주기를 주 단위로 줄이려 합니다. [더서킷리](https://thecircuitry.to/article/musk-says-spacex-can-train-a-36t-parameter-model-in-about-20-days-my3nkp9n)

## 오늘의 시사점

첫째, 쌓아 두지 않은 정보는 새지 않습니다. 공격 비용이 내려갈수록 방어 기술만큼 보관 기간을 줄이는 일이 중요합니다. 서비스를 운영한다면 목적이 끝난 개인정보가 외부에서 접근할 수 있는 곳에 남아 있는지부터 확인할 만합니다.

둘째, 에이전트 시대의 책임은 기록에서 시작됩니다. 인도와 일본의 문서는 모두 누가 무엇을 허락했는지를 묻습니다. 퀘스마의 실험도 같은 결론에 닿습니다. 에이전트가 실제로 실행한 명령과 접속 기록을 남기지 않으면 백도어가 작동해도 알 수 없습니다.

셋째, 발표된 숫자와 검증된 숫자를 구분해야 합니다. 오늘 뉴스에는 근거를 공개하지 않은 'AI 해킹' 판단과 논문 없는 학습 속도 주장이 함께 있었습니다. 둘 다 사실일 수 있지만, 근거가 나올 때까지는 추정으로 다루는 것이 맞습니다.

[주간경향](https://weekly.khan.co.kr/article/202612252000011/) / [퀘스마](https://quesma.com/blog/backdooring-open-weight-models/)

---

## 📎 참고 자료

1. [주간경향 — AI 해킹에 뚫린 관세청 "86만명 개인정보 유출 추정"](https://weekly.khan.co.kr/article/202612252000011/)
2. [AI타임스 — 관세청, AI 해킹 추정 공격에 여행자 86만명 개인정보 유출](https://www.aitimes.com/news/articleView.html?idxno=218874)
3. [블록템포 — 北韓駭客用美系 AI 工具竊幣逾 4 億美元 (WSJ 보도 인용)](https://blocktempo.com/wsj-north-korea-hackers-american-ai-facestealer-400m)
4. [테크밈 — Hackers behind North Korea's FaceStealer scheme used US AI tools (WSJ)](https://www.techmeme.com/261225/p16)
5. [AI.info — PaperCut warns of AI-generated attacks, schedules security fixes](https://ai.info/news/papercut-ai-generated-attacks-security-update)
6. [AI.info — India seeks views on AI law and liability for autonomous agents](https://ai.info/news/india-ai-law-consultation-agent-liability)
7. [AI.info — Japanese forum wants AI providers to cover agents' out-of-mandate orders](https://ai.info/news/japan-personal-ai-forum-white-paper-shopping-errors)
8. [퀘스마 — We backdoored an open-weight model in a day](https://quesma.com/blog/backdooring-open-weight-models/)
9. [AI타임스 — EU AI 과학자문단 "AI의 재귀적 자기개선 막을 국제 협약 필요"](https://www.aitimes.com/news/articleView.html?idxno=218867)
10. [AI타임스 — 교황·찰스 국왕, 성탄절 메시지서 AI 경고..."인간이 기술 발전의 기준"](https://www.aitimes.com/news/articleView.html?idxno=218875)
11. [더서킷리 — Musk says SpaceX can train a 3.6T-parameter model in about 20 days](https://thecircuitry.to/article/musk-says-spacex-can-train-a-36t-parameter-model-in-about-20-days-my3nkp9n)
