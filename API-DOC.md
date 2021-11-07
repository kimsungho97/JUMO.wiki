JUMO 서버에서 제공하는 API들을 정리한 문서입니다.

## 유저관리

### 로그인
POST /api/login
```json
req body
{	
	"id": "String",
	"password": "String"
}

res body
{
	"result" : "true|false"
	"id" : "String",
	"balance" : "Number",
	"error" : "msg",
	"token" : "string" 
}
```

### 로그아웃
POST /api/logout
```json
req body
{	
	"id": "String"
}
```

### 회원가입
POST /api/signup
```json
req body
{	
	"id": "String",
	"password": "String"
}

res body
{
	"result": "true|false"
	"error": "msg"
}
```

### 유저 정보 조회
GET /api/userinfo
```json
res body
{
	"result": "true|false"
	"id" : "String",
	"balance": "Number",
	"error": "msg"
}
```
### 주문내역 조회
GET /api/history
```json
res
{
	"data":	{
		[
			"date": "0000-00-00",
			"stockName": "String",
			"stockCode": "String",
			"amount" : "Number",
			"type": "String",
			"total": "Number"
		],
		...
	}
}
```
### 유저 자산 초기화
POST /api/resetUser<br/>
요청 http 바디 비어도 된다.
```json
req body
{	
}
```
### 유저 총 자산 정보
GET /api/totalasset
요청 http 바디 비어도 된다.
```json
req body
{
    "userId": "c", 
    "valuationLoss": "0", #손익
    "valuationLossRate": "0.0", #손익률 
    "valuationAmount": "10800" #평가금액
}
```
### 유저 모든 종목 종목 별 투자 정보
- 종목명: "name"
- 평가손익 : "valuation loss"
- 수익률: "yield"
- 잔고수량: "remaining amount"
- 평가금액: "valuation amount"
- 평균매입가: "average purchase price"
- 현재가: "current price"
GET /api/chart?stockname=~
```json
[year,month,day,o,h,l,c,adjust]
res body
{
	"data" : 
	[
		{
			"name" : "NAVER",
			"valuationLoss" : 0.0,
			"yield" : 0.0,
			"remainingAmount" : 2,
			"valuationAmount" : 825000,
			"averagePurchasePrice" : 412500,
			"currentPrice" : 412500
		},
                ...
	]
}
```
## 주식 예측 & 차트
### 모든 종목 이름 코드
GET /api/chartlist
```json
res body
{
	"chartlist":[
		{
                    "name": "String",
                    "code": "String"
                },
		    ...
	]
}

example
{
        "chartlist": [
                {
                    "code": "000020.KS",
                    "stockName": "동화약품"
                }, 
                    ...
        ]
}
```
### 특정 종목 리스트 (쿼리파라미터로 종목이름)
GET /api/chart?stockname={종목이름}
```json
[year,month,day,o,h,l,c,adjust]
res body
{
	"data": [
                [2017, 1, 2, 3070, 3070, 3040, 3050, 2320],
                [2017, 1, 3, 3060, 3060, 3030, 3050, 465],
                [2017, 1, 4, 3070, 3070, 3060, 3060, 1180],
                [2017, 1, 5, 3070, 3070, 3060, 3060, 60],
                [2017, 1, 6, 3060, 3060, 3030, 3060, 2045],
                [2017, 1, 9, 3060, 3060, 3040, 3050, 1015],
	        ...
		]
}
```
### 현재 실시간 주가 가져오기
GET api/stockprice?stockId={종목 코드}
```json
res body
{
    "price": 408500
}
```
### 종목 추세 확인 및 추천결과
GET api/stockprice?stockId={종목 코드}
```json
res body
{
    "data": [
        "SELL", #long term
        "BUY" #short term
    ]
}
```
## 모의투자 매수 매도 주문
### 주식 매수 매도
POST api/trade
```json
req body
req
{
	"type":"buy|sell",
	"stockName": "String",
	"stockCode": "String",
	"amount" : "Number"
}

res
{
	"result": "true|false",
	"msg": "String"
}
```
