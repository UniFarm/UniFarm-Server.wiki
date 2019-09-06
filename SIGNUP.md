## 회원 가입

| 메소드 | 경로                   | 짧은 설명 |
| ------ | ---------------------- | --------- |
| POST | /users/signup | 회원가입   |

### 요청 헤더

```json
Content-Type : application/json,
Authorization : <token>
```

### 요청 바디 

```json
{
	"user" :{
		"password" : "unifarmpassword",
    	        "email" : "ywooo21@gmail.com",
    	        "name" : "박영우",
    	        "entranceYear" : "15",
    	        "major" : "아트앤테크놀로지",
		"gender" : "M"
	},
	"keywords":[
			{"info" : "공대"}, 
			{"info" : "코딩"}
		]
}
```
### 응답 바디

#### 회원 가입 성공

```json
{
    "status": 201,
    "message": "회원 가입 완료",
    "data": null
}
```

#### 회원 가입 실패

```json
{
    "status" : 600,
    "message" : "회원 가입 실패",
    "data" : null
}
```