

| 메소드 | 경로                     | 설명           |
| ------ | ------------------------ | -------------- |
| PUT    | /hearts/:music_idx/:isChecked | 음악 좋아요 개수 정보 업데이트 |

### 

## 좋아요를 누르지 않은 상태로 하트 버튼을 클릭하는 경우라면 
+ :isChecked 값을 0으로 넣어주세요 (하트 개수 증가와 함께 isChecked값을 1으로 바꿔줍니다)

## 좋아요가 눌러진 상태로 하트 버튼을 클릭하는 경우라면 
+ :isChecked 값을 1으로 넣어주세요 (하트 개수 감소와 함께 isChecked값을 0으로 바꿔줍니다)


## Request Header

```
{
    "Content-Type": "application/json"
}
```



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
|:company_idx | 각 회사의 id값 | INT | NOT NULL |
|:company_hearts| 각 회사의 좋아요 수 | INT | NOT NULL|



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "회사 좋아요 개수 업데이트 성공",
    "data": [
        {
            "company_name": "카카오",
            "company_hearts": 2
        }
    ]
}
```

+ company_name: 회사 이름
+ company_hearts:좋아요 개수 

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

- 업데이트 에러 

```json
{
    "status": 500,
    "success": false,
    "message": "회사 좋아요 개수 업데이트 실패"
}
```

### ㅤ

### ㅤ