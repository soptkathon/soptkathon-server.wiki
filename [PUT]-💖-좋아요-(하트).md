

| 메소드 | 경로                     | 설명           |
| ------ | ------------------------ | -------------- |
| PUT    | /hearts/:music_idx/:isChecked | 음악 좋아요 개수 정보 업데이트 |

### 

+ 좋아요를 누르지 않은 상태로 하트 버튼을 클릭하는 경우라면 :isChecked는 0
+ 좋아요가 눌러진 상태로 하트 버튼을 클릭하는 경우라면 :isChecked는 1

<br/>

+ isChecked에 0을 대입하면 좋아요를 누르는 것이므로 하트 개수가 1 증가합니다
+ isChecked에 1을 대입하면 좋아요를 취소하는 것이므로 하트 개수가 1 감소합니다


## Request Header

```
{
    "Content-Type": "application/json"
}
```



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
|:music_idx | 음악 id값 | INT | NOT NULL |
|:isChecked| 좋아요 눌러진 상태 유무 | INT | |



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "음악 좋아요 업데이트 성공",
    "data": [
        {
            "title": "서울의 겨울비 내리는 저녁 산책과 빗소리",
            "num_of_hearts": 16,
            "isChecked": 1
        }
    ]
}
```

+ title: 음악 콘텐츠 타이틀 
+ num_of_hearts: 해당 음악 좋아요 개수 
+ isChecked: 좋아요가 눌러진 상태 유무 (1이면 좋아요 누른상태/ 0이면 좋아요 누르지 않은 상태)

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
    "message": "음악 좋아요 개수 업데이트 실패"
}
```

### ㅤ

### ㅤ