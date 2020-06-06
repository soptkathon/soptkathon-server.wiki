
### URI

| 메소드 | 경로                           | 설명      |
| ---- | ------------------------------ | --------- |
| POST    | /user/signin | 회원 로그인 |

#### 더미데이터 ID: hello12, PW: fl0wer


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
	"id" : "hell012",
	"password" : "fl0wer"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjI5LCJpYXQiOjE1OTE0ODIwOTMsImV4cCI6MTU5MTQ4NTY5MywiaXNzIjoib3VyLXNvcHQifQ.RrqVGb5VCv7lnrmA6oHBSlNyY6xlhP2UtH5CNoEN5kI"
    }
}
```


### < Fail >

- 데이터 누락 (id나 password 값이 없을 때)

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

- 회원 정보가 없을 때 (id값이 존재하지 않을 때)

```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

- 비밀번호가 일치하지 않을 때

```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 맞지 않습니다."
}
```
