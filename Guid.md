Loadmap
===
> 아래 리스트중 `[✓]` 항목은 `9월~11월` 목표입니다.

#### Feature
- [X] 고객 알림: `예약 확정`, `결제 영수증`, `노쇼 방지 메세지`
- [ ] 고객 예약: 고객과 챗봇의 대화를 통해 헤어샵에 `예약을 생성`
    - [x] `예약링크`(웹앱 링크) 전달
    - [X] 명령어 기반
    - [ ] 자연어 기반
- [ ] 컨텐츠 추천
    - [x] fake data: 임의로 생성해둔 컨텐츠 웹뷰 링크 전달
    - [ ] real data: 유저에게 `개인화된` 컨텐츠 웹뷰 링크 전달
- [ ] 고객 관리: 헤어관리법, 리마인더 제공

![bot1](./imgs/chatbot_1.png)
![bot1](./imgs/chatbot_2.png)

#### Channel
- [x] Kakaotalk: 알림톡, 친구톡
- [ ] Facebook messanger


Issues with Kakaotalk
===

고객이 대화하는 대상
- 헤어샵: 헤어샵 계정의 `카카오플러스친구` 필요
- 콜라보 챗봇: 콜라보 계정의 `카카오플러스친구`로 대리
> `도도포인트` 사례: 프로모션이벤트로 `도도포인트 설치` + `카카오플러스친구 대리 생성`: 적립금 메세지가 `가맹주 주체`로 전달


Kakaotalk Bizmessage
===
[homepage](https://bizmessage.kakao.com/#none), [가이드 문서](https://bizmessage.kakao.com/assets/file/bizmessage.pdf)

![api_category](./imgs/kakao_api_category.png)

### 알림톡: 
`전화번호`를 통해 메세지를 보냄(친구 수락 없이 보낼수 있음), API가 공개되어 있지 않고 지정된 업체를 통해서 사용해야함, ex)[API STORE](https://www.apistore.co.kr/api/apiViewPrice.do?service_seq=558)

#### 구현 기능
- `고객 알림` 메세지 전송
- `컨텐츠 추천` 메세지 전송
- `고객 관리` 메세지 전송

### 친구톡
`친구 수락`한 고객들에게 광고성 메세지 전달 가능, 대화 가능(챗봇 연동)

#### 구현 기능
- `고객 예약`: `자동응답`기능 구현

![api_category](./imgs/auto_feedback.jpg)

#### Spec
- Google Compute(App) Engine, Node.JS, ES6, Firebase, Kakao API

#### 참고 자료
- [카카오 플러스친구 공식 계정(github)](https://github.com/plusfriend)
- [Node.JS로 카카오봇 만들기](https://cheese10yun.github.io/kakao-bot-node)
- [[공개용 S/W 개발] 카카오톡 채팅봇(챗봇)](http://myeonguni.tistory.com/1553)
- [https://developer.ibm.com/kr/cloud/bluemix/watsonservice/2017/01/13/watsonchatbot-1-watson-conversation/](https://developer.ibm.com/kr/cloud/bluemix/watsonservice/2017/01/13/watsonchatbot-1-watson-conversation/)