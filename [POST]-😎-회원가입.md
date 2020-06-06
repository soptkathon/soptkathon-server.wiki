
### URI

| 메소드 | 경로                           | 설명      |
| ---- | ------------------------------ | --------- |
| POST    | /user/signup | 회원 가입 |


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
    "message": "회원 가입 성공",
    "data": {
        "userIdx": 30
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

- 이미 가입된 회원일 때 (이미 사용 중인 아이디가 존재할 때)

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```

- 데이터베이스 오류 (INSERT 오류)

```json
{
    "status": 600,
    "success": false,
    "message": "데이터베이스 오류"
}
```
