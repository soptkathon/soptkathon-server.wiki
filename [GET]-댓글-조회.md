
### URI

| 메소드 | 경로                           | 설명      |
| ---- | ------------------------------ | --------- |
| GET    | /comments/:musicIdx| 댓글조회 |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
|:music_idx | 음악 id값 | INT | NOT NULL |

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "댓글 조회 성공",
    "data": {
        "data": [
            {
                "commentIdx": 1,
                "musicIdx": 3,
                "comment_contents": "목적지 없이 어디론가 가듯 조금의 긴장, 불안함과 설렘이 느껴지네요 신기한 꿈을 꿀것 같아요?"
            },
            {
                "commentIdx": 2,
                "musicIdx": 3,
                "comment_contents": "일본에서 짧게든 길게든 지냈던 사람에겐 언제라도 추억을 불러일으키는 소리일듯... 눈 감고 들으니 몸까지 함께 덜컹거리는 느낌."
            },
            {
                "commentIdx": 3,
                "musicIdx": 3,
                "comment_contents": "일본에 유학 생활하다가 얼마 전에 귀국했는데... 아무 생각 없이 듣던 지하철 소리가 이렇게나 반가울 줄이야? 일 끝나고 집까지 거리가 꽤 멀어서 붐비던 지하철 속에서 축 처진 몸을 벽에 기대어 자장가 삼아 잠시 눈을 붙이던 그때가 생생하게 떠오르면서 묘한 감정이 드네요? 정말 감사합니다!! 잘 들을게요??✨"
            }
        ]
    }
}
```

### <Fail>

- 데이터가 없을 경우

```json
{
    "status": 400,
    "success": false,
    "message": "작성된 댓글이 없습니다.",
}
```

- 업데이트 에러 

```json
{
    "status": 500,
    "success": false,
    "message": "댓글 조회 실패"
}
```

