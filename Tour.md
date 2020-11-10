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
