## 프로젝트 ERD와 엔티티 다이어그램

1. price는 모든 종목의 하루 ohlc 개체입니다. 
2. holding 은 각 종목별 보유량, 평균 매수가, 종목 코드, 종목 이름, 종목 자산이 있는 일종의 종목 지갑입니다. 
2. orders는 유저의 주문 내역(history) 개체입니다. 주문 수량 주문 시 주식 가격, 주문 시간, 종목이름, 종목코드, 거래 종류(매수, 매도)가 있습니다.

### ERD<br/>
<img src="https://user-images.githubusercontent.com/58928739/140644685-3d177186-9cbc-46bd-8e53-06ef2f0c9d07.png" width="60%" height="60%"/><br/>
### 엔티티 다이어그램<br/>
<img src="https://user-images.githubusercontent.com/58928739/140644693-3744c2f2-fc07-4624-9a05-48035fbf0dba.png" width="60%" height="60%"/><br/>