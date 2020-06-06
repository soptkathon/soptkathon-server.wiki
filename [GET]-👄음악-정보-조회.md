
### URI

| 메소드 | 경로                           | 설명      |
| ---- | ------------------------------ | --------- |
| GET    | /music/list | 뮤직리스트 조회 | 음악에 대한 모든 정보를 가져오는 API  |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

#### ㅤ
## Response

### < Success >
```json
{
"status": 200,
    "success": true,
    "message": "뮤직리스트 조회 성공",
    "data": {
        "musicList": [
            {
                "musicIdx": 1,
                "title": "서울의 겨울비 내리는 저녁 산책과 빗소리",
                "contents": "비내리는 호남선~~",
                "youtube_url": null,
                "largeCategory": "아시아",
                "smallCategory": "한국",
                "backgroundImageUrl": "https://unsplash.com/photos/uFomxGheuGk",
                "num_of_hearts": 10,
                "isChecked": 1
            },
            {
                "musicIdx": 2,
                "title": "서울 청계천 달빛 산책",
                "contents": "서울 청계천의 밤길을 걸어보아요 ",
                "youtube_url": null,
                "largeCategory": "아시아",
                "smallCategory": "한국",
                "backgroundImageUrl": "https://unsplash.com/photos/0eNFEQOvqks",
                "num_of_hearts": 100,
                "isChecked": 0
            },
            {
                "musicIdx": 3,
                "title": "도쿄 야마노테선 한 바퀴",
                "contents": "도쿄 사람들에게는 매우 평범하고 일상적인 공간, 야마노테선. 하지만 여행자가 느끼",
                "youtube_url": "https://youtu.be/Rrg9tM6s80o",
                "largeCategory": "아시아",
                "smallCategory": "일본",
                "backgroundImageUrl": "https://unsplash.com/photos/C86gi0SZ6Mo",
                "num_of_hearts": 25,
                "isChecked": null
            },
            {
                "musicIdx": 4,
                "title": "오키나와 국제거리 사거리 신호등 소리",
                "contents": null,
                "youtube_url": "https://youtu.be/d5QmHnF3Ip8",
                "largeCategory": "아시아",
                "smallCategory": "일본",
                "backgroundImageUrl": "https://unsplash.com/photos/DGsqL2j028E",
                "num_of_hearts": 300,
                "isChecked": 1
            },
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
    "message": "리스트가 없습니다.",
}
```

- 업데이트 에러 

```json
{
    "status": 500,
    "success": false,
    "message": "음악 정보 조회 실패"
}
```
