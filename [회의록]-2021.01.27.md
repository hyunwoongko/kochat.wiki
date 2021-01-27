## Project : Dialobot
- 프로젝트 목표 : **한국어 챗봇 빌더를 개발하고 데이터셋을 구축**하는 프로젝트
- 프로젝트 기간 : 딱히 정해진 것은 없음. 아마 2021년 내내 개발.
- 프로젝트 멤버 (총 7인) : 
  - NLU 팀 : 고현웅, 김성현, 정환석, 이윤재
  - NLG 팀 : 고현웅, 김성현, 양수영, 나영윤
  - UI 팀 : 고현웅, 이상지
- 사용 라이브러리 : 
  - web development : `react.js` + `spring` + `flask`
  - nlp modeling : `pytorch-lightning` + `transformers`
  - code styling : `google docstring` + `yapf`
- 프로젝트 관리 : 
  - 문서 관리 : `github wiki`
  - 이슈 관리 : `github issue`
  - 프로젝트 관리 : `zenhub`
  - 팀장(고현웅)이 작업 할당 + 매주 회의 진행

<br><br>

## 프로젝트 목록
## 1. Koslot (전원)
- **외국의 유명 Slot filling 데이터셋을 한국어로 번역하고 Human correction을 거쳐서 벤치마크로 만들자.**
- 번역기를 이용해서 데이터셋을 전부 영어로 번역하고 NER 모델을 사용하여 pseudo dataset을 만든다.
- 그 이후에 사람이 일일이 확인하여 잘못된 샘플에 대한 수정을 진행한다. (말투 + NER)
- 일단 가장 먼저 한 가지 데이터 셋에 대해서 진행하고, 추후에 다른 데이터 셋에 대해서도 진행한다.

<br><br>

## 2. Website (UI 팀)
- **일반인도 사용 가능한 형태의 웹 기반 UX/UI를 제공하기 위한 프로젝트.**
- 사용자가 데이터를 작성할 수 있고 모델을 학습시키고 배포할 수 있는 웹 페이지.
- RESTful API를 지원하며 사용자의 컴퓨터가 서버가 되는 형태가 될 듯 함.
- 우선 Frontend 먼저 작업을 진행. Backend는 Kochat 라이브러리가 개발되면 붙이기로.
- **TODO : 외부 API (e.g. 기상청 API) 붙이는 부분에 대한 고민 필요**
- **TODO : 템플릿 선정 필요. (비용 발생시 나눠서 내면 좋을 듯)**

<br><br>

## 3. Kochat
- **오픈소스 한국어 챗봇 빌더를 개발하기 위한 프로젝트.** 다양한 서브 프로젝트로 나뉘어짐.
- **라이브러리 (`import kochat`) 형태로 만드는 것이 목표.** 완성 이후에 웹과 연결 예정.
- 프로그램 실행을 위한 최소사양과 권장사양 논의가 필요함.

<br>

### 3.1. NLU modeling (NLU 팀)
- DistilKoBERT를 이용해 **Intent + Entity Joint Detection 가능한 모델**을 개발.
- Fallback checking 실험 수행
  - (1) Metric learning (e.g. Cosface, Centerloss)
  - (2) Calibration (e.g. Temperature Scaling)
  - **TODO : 관련 연구 조사 필요**

<br>

### 3.2. MRC modeling (NLU 팀)
- **MRC 기술을 챗봇에 어떻게 녹여 볼 수 있을지 실험**을 수행.
  - "배달 시간은 몇시까지야?"과 같은 모든 질문을 Slot filling으로 구현하는 것은 합리적이지 못함.
- **Opendomain QA 모델을 이용하여 이 문제를 해결해보고자 함.**
  - 먼저 챗봇의 Owner에게 사전에 문서들을 업로드 할 수 있게 함. (e.g. "배달시간은 10시까지이며~~ ")
  - 챗봇의 User가 Query를 입력하면 해당 Document를 Retrieval함.
  - 그 후, Context + Query로 Answer를 찾아서 사용자에게 반환함.
- 데이터는 KorQuAD 1.0으로 학습할 것이며 모델은 DistilKoBERT를 이용할 예정.
- **TODO : 리트리벌 방식에 대해서는 더 논의해볼 필요가 있음.**

<br>

### 3.3. Paraphrase modeling (NLG 팀)
- 챗봇 빌더의 가장 큰 문제는 **사용자가 데이터를 입력하기 어렵다는 것**에 있음.
- 만약 **한 문장을 입력하면, 해당 인텐트에 해당하는 문장을 다수개 페러프레이즈 하기 위한 모듈**을 개발
- 생성된 문장을 Intent Detection 모듈에 인퍼런스 해서 통과한 경우만 제공하는 필터링 메커니즘 적용
- SKT의 KoBART를 기반으로 구현할 것이며 체크포인트를 공개할 것.
- 데이터는 [paraKQC](https://github.com/warnikchow/paraKQC) + [Question Pair](https://github.com/songys/Question_pair) + 자체 제작 데이터 이용 예정.

<br>

### 3.4. Management modeling (미정)
- **DST나 DP 같은 부분들도 모델 베이스로 해볼 수 있다고 생각함.**
- 아직 구체적인 계획은 서지 않았음. 
- **TODO : 문헌조사를 좀 해봐야 할 듯 함.**

<br>

### 3.5. Response modeling (NLG 팀)
- **만들어진 Slot을 입력받아서 이에 적절한 대답을 생성하는 작업 (Slot2Response)**
- {날씨: '맑음', 날짜: '오늘'}과 같은 입력으로 '오늘 날씨는 맑음입니다.' 같은 문장을 생성.
- 모델은 SKT의 KoBART를 사용해 볼 수 있으며 데이터셋은 직접 만들어야 할 것으로 보임.
- **TODO : 마찬가지로 문헌조사를 좀 해봐야 할 듯 함.**

<br><br>

## 4. 산출물
- 오픈소스 소프트웨어 : 많은 사람들이 무료로 챗봇 빌더를 사용할 수 있게 됨.
- 데이터셋 : 최소 2개의 데이터셋을 공개 할 수 있음 (Koslot, Slot2Response)
- 논문 : 우선은 arXiv에 여러편의 논문을 아카이빙 하는 것이 목표.
  - (1) Opensource : Kochat
  - (2) Dataset : Koslot
  - (3) Research : Slot2Response
  - (4) Research : Fallback checking

<br><br>

## 5. Git branching 전략
<img src="https://user-images.githubusercontent.com/38183241/106024679-5b589a80-610b-11eb-9aa7-4aa3677d1316.png" width=360>

<br><br>

## 6. 다음 주 논의 사항
- 문헌 조사 계획 수립.
- 프론트 엔트 템플릿 선정.