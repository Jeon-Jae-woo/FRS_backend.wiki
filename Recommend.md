# Recommend API
  - 유저의 성별, 나이, 국적을 받아서 관광지를 추천해주는 API
  - 성별, 나이, 국적 통계를 바탕으로 수치가 가장 높은 지역을 추천

<br>


- endpoint
  - **[GET] /recommend**

---

# [GET] /recommend
- 유저의 정보를 분석하여 추천 관광지 리스트 조회

## Headers
- 유저의 정보가 필요하므로 토큰이 반드시 들어가야함
- 인증이 실패한 경우 Exception Message가 반환됨
```
{
    "Authorization":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWV3b282OEBuYXZlci5jb20iLCJyb2xlcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNjA....."
}
```

## Parameter 
- page
```
    ipAddress/recommend?page=0 -- 1페이지는 0부터 시작
```

## Body
- X

## Response
- 성공
  - 유저를 분석한 결과 Cuisine 수치가 가장 높게 나와 Cuisine 관광지 리스트 반환
```
{
    "_embedded": {
        "tupleBackedMapList": [
            {
                "address": "52, Jagalchihaean-ro, Jung-gu, Busan\n\t\t\t",
                "id": 2893,
                "tourName": "Jagalchi Market Dried Seafood Section (부산 자갈치시장 건어부)",
                "bigCol": "Cuisine",
                "summery": "As a main attraction in Busan, Jagalchi Market is one of the largest seafood markets in Asia. It was formed in the aftermath of the Liberation in 1945 and the Korean War in 1950 when refugees and merchants began to sell and exchange seafood there. It sells virtually everything caught in the sea. Its second floor specializes in dried seafood such as dried anchovies, shrimp, dried clams, dried pollacks and so on. These items are not only fresh but also inexpensive. Both retail and wholesale purchases are available.",
                "smallCol": "Korean Restaurants",
                "midCol": "Restaurants"
            },
            {
                "address": "52, Jagalchihaean-ro, Jung-gu, Busan\n\t\t\t",
                "id": 2894,
                "tourName": "Jagalchi Market Live Fish Section (자갈치시장 활어부)",
                "bigCol": "Cuisine",
                "summery": "Jagalchi Market was formed by the people who populated the area after the Liberation in 1945, and the Korean War. As one of the largest seafood markets in Asia, the market offers all kinds of seafood to visitors. It is crowded by merchants and visitors every day and a popular attraction among tourists who want to taste fresh seafood. Its Live Fish Section is the most popular section in the market among visitors enjoying fresh sashimi. Visitors can choose live fish to their likings and eat it sashimi-style.",
                "smallCol": "Korean Restaurants",
                "midCol": "Restaurants"
            },
            {
                "address": "71-1, Gonghang-ro  811(palbaeksibil)beon-gil, Gangseo-gu, Busan\n\t\t\t",
                "id": 2895,
                "tourName": "Traditional Korean Folk Food (한국민속식품-부산)",
                "bigCol": "Cuisine",
                "summery": "The Traditional Korean Folk Food Store is visited frequently by Japanese tourists, and is located beside the police station at the gateway to Gimhae International Airport.",
                "smallCol": "Korean Restaurants",
                "midCol": "Restaurants"
            },

        ...

        ]
    },
    "_links": {
        "first": {
            "href": "http://localhost:8080/recommend?page=0&size=10"
        },
        "self": {
            "href": "http://localhost:8080/recommend?page=0&size=10"
        },
        "next": {
            "href": "http://localhost:8080/recommend?page=1&size=10"
        },
        "last": {
            "href": "http://localhost:8080/recommend?page=45&size=10"
        }
    },
    "page": {
        "size": 10,
        "totalElements": 454,
        "totalPages": 46,
        "number": 0
    }
}
```

- 실패
  - 토큰이 유효하지 않거나 없는 경우
```
{
    "localDateTime": "2020-11-11T11:39:39.085",
    "message": "token not valid",
    "details": "uri=/recommend"
}
```



