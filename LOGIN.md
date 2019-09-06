## 로그인

| 메소드 | 경로                   | 짧은 설명 |
| ------ | ---------------------- | --------- |
| POST | /users/login | 로그인 |

### 요청 헤더

```json
Content-Type : application/json,
Authorization : <token>
```

### 요청 바디 

```json
{
	"email" : "ywooo21@gmail.com",
	"password" : "unifarmpasswordEFE"
}
```
### 응답 바디

#### 로그인 성공

```json
{
    "status": 201,
    "message": "로그인 성공",
    "data": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ1bmlmYXJtIiwidXNlcl9JZHgiOjl9.2FguegbBxWfn_MvGHkdQzpssoBXh-GWvQQInVZBuZgE"
}
```

#### 로그인 실패

```json
{
    "status": 401,
    "message": "로그인 실패",
    "data": null
}
```