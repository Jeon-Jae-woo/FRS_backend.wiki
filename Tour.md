# Tour API
  - 관광지 정보 조회, 관광지 리스트
  - **추가적인 수정 작업 더 필요함**
    - 이미지 작업 추가 필요

<br>

- endpoint
  - **[GET] /tour/{id}**
  - **[GET] /tour/list**
  - **[GET] /tour/address**
  - **[GET] /tour/list/{thema}**

---
# [GET] /tour/{id}
- 관광지 정보 조회

## Headers
- X

## Parameter
```
    ipAddress/users/{id} -- id 부분에 관광지 id를 넣어서 보냄
```

## Body
- X

## Response
- 성공
- **200 Ok**
```
{
    "id": 1,
    "tourName": "kow",
    "bigCol": "Nature",
    "midCol": "Natural Sites",
    "smallCol": "Waterfalls",
    "address": "398-23, Singmurwon-gil, Cheongyang-eup, Cheongyang-gun, Chungcheongnam-do",
    "longitude": "126.7606634539",
    "latitude": "36.4337812374",
    "summery": "Kohwun Garden opened \non April 28, 2003, following the collection, planting, and cultivation&nbsp;of \na wide range of plants and trees. The garden is about 200,000㎡, and the half of the area is \nused for educational purposes. It is home to at least 15 rare or endangered plant species \nincluding Miseonnamu (Abeliophyllum distichum Nakai) and Euryale ferox Salisbury, \nin addition to nearly 4,500 species of plant genetic resources.   <br>The garden \nalso runs education programs and hands-on activities for professionals and non-professionals \nalike."
}
```

- 실패
  - 관광지가 존재하지 않는 경우 - **404 Not Found**
```
{
    "localDateTime": "2020-06-30T16:07:37.324",
    "message": "Tour Not Found",
    "details": "uri=/tour/3"
}
```


<br>
<br>

# [GET] /tour/list
- 관광지 리스트
- 관광지 이름으로 검색 가능
- 10개씩 끊어서 보내줌

## Headers 
- X

## Parameter
- Parameter를 보내지 않으면 기본적으로 모든 관광지 list와 1페이지(page=0)으로 조회하여 리스트를 보내줌
```
    name="관광지 이름" // full name은 필요 없음(ko를 입력하면 이름에 ko가 들어간 관광지 리스트를 조회함)
    page=0 // 1페이지는 0부터 시작
```
- ex)localhost:8181/tour/list?name="dd"&page=0

## Body
- X

## Response
- 성공
```
{
    "_embedded": {
        "tupleBackedMapList": [ // 관광지 리스트
            {
                "id": 1,
                "midCol": "Natural Sites", // 분류
                "smallCol": "Waterfalls", // 분류
                "tourName": "kow", // 관광지 이름
                "bigCol": "Nature" // 분류
            },
            {
                "id": 2,
                "midCol": "Natural Sites",
                "smallCol": "Waterfalls",
                "tourName": "kow",
                "bigCol": "Nature"
            }
        ]
    },
    "_links": {
        "self": {
            "href": "http://localhost:8181/tour/list?page=0&size=10" // 현재 페이지
        }
    },
    "page": {
        "size": 10, // 10개씩 끊어서 보내줌
        "totalElements": 2, // total 관광지
        "totalPages": 1, // 페이지 수
        "number": 0
    }
}
```

- 첫 페이지가 아닌 다른 페이지인 경우
```
{
    "_embedded": {
        "tupleBackedMapList": [ 
            {
                "id": 11,
                "midCol": "Natural Sites",
                "smallCol": "Waterfalls",
                "tourName": "kow",
                "bigCol": "Nature"
            }
        ]
    },
    "_links": {
        "first": { // 첫 페이지 엔드 포인트
            "href": "http://localhost:8181/tour/list?page=0&size=10"
        },
        "prev": { // 이전 페이지 엔드 포인트
            "href": "http://localhost:8181/tour/list?page=0&size=10"
        },
        "self": { // 현재 페이지 엔드 포인트
            "href": "http://localhost:8181/tour/list?page=1&size=10"
        },
        "last": { // 마지막 페이지 엔드 포인트
            "href": "http://localhost:8181/tour/list?page=1&size=10"
        }
    },
    "page": {
        "size": 10,
        "totalElements": 11,
        "totalPages": 2,
        "number": 1
    }
}
```
<br>
<br>

# [GET] /tour/address
- location 관광지 리스트

## Headers
- X

## Parameter
- parameter를 보내지 않으면 동작하지 않음
- parameter는 location에 맞는 name으로 보내야 동작
```
    location="지역이름"
    page=0 // 1페이지는 0부터 시작
```
- ex) localhost:8080/tour/list/address?location="Seoul"&&page=0

## Body
- X

## Response
- 성공
```
{
    "_embedded": {
        "tupleBackedMapList": [
            {
                "address": "323, Sowol-ro, Yongsan-gu, Seoul\n\t\t\t",
                "id": 4,
                "tourName": "Namsan Botanical Garden (남산 야외식물원)",
                "bigCol": "Nature",
                "summery": "Namsan Outdoor Botanical Garden opened its doors on February 18, 1997 in Hannam-dong, where the residential complex for foreigners once stood before it was demolished in 1994. Covering an area of around 59㎡, it is divided into 13 themed gardens with a total 117,132 plants from 269 species. Among this diversity, 60,912 plants from 129 species are tree types and 56,220 plants from 140 species are grass types. The 13 themed gardens include a garden of herbal medicine, apricot trees, wildflowers, royal azaleas, shrubs, and commercial plants.",
                "smallCol": "Nature",
                "midCol": "Natural Sites"
            },
            {
                "address": "57, Hoegi-ro, Dongdaemun-gu, Seoul\n\t\t\t",
                "id": 39,
                "tourName": "Hongneung Arboretum (홍릉수목원)",
                "bigCol": "Nature",
                "summery": "Hongneung Arboretum was the first arboretum in Korea, established in 1922 when experimental forests were built on Hongneung Royal Tomb, the burial mound of Queen Myeong-Seong. Hongneung Arboretum is managed by the Korea Forest Service, and houses a variety of domestic and international plants for both visitors to enjoy and researchers to study. The arboretum and Forest Sciece Exhibition Hall are open to the public. Student groups can enjoy natural science and forestry experiences with advanced reservation.",
                "smallCol": "Nature",
                "midCol": "Natural Sites"
            },

        ...

        ]
    },
    "_links": {
        "first": {
            "href": "http://localhost:8080/tour/list/address?page=0&size=10"
        },
        "self": {
            "href": "http://localhost:8080/tour/list/address?page=0&size=10"
        },
        "next": {
            "href": "http://localhost:8080/tour/list/address?page=1&size=10"
        },
        "last": {
            "href": "http://localhost:8080/tour/list/address?page=54&size=10"
        }
    },
    "page": {
        "size": 10,
        "totalElements": 543,
        "totalPages": 55,
        "number": 0
    }
}
```

- 실패
  - location을 보내지 않은 경우
```
{
    "localDateTime": "2020-11-11T11:17:24.448",
    "message": "Tour Not Found",
    "details": "uri=/tour/list/address"
}
```

<br>
<br>


# [GET] /tour/list/{thema}
- 테마 종류에 맞는 관광지 리스트

## Headers
- X

## Parameter
```
    ipAddress/tour/list/{thema} -- {thema}에 해당하는 테마를 입력하고 보냄(shopping...Cuisine...)
    ipAddress/tour/list/{thema}?page=0 -- 1페이지는 0부터 시작
```

## Body
- X

## Response
- 성공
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

        ...

        ]
    },
    "_links": {
        "first": {
            "href": "http://localhost:8080/tour/list/Cuisine?page=0&size=10"
        },
        "self": {
            "href": "http://localhost:8080/tour/list/Cuisine?page=0&size=10"
        },
        "next": {
            "href": "http://localhost:8080/tour/list/Cuisine?page=1&size=10"
        },
        "last": {
            "href": "http://localhost:8080/tour/list/Cuisine?page=45&size=10"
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

- 실패할 경우 빈 리스트가 반환됨