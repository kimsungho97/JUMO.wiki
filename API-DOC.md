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
### 유저 정보 조회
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
