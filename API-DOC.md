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
GET /api/chart?stockname=~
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


