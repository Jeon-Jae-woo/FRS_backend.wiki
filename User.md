# User API
  - JWT 인증 기반
  - 유저 CRUD 제공, 로그인 기능
  - /users/** , /admin/** 경로로 접근시 헤더에 토큰을 넣어서 보내야함
  - 회원가입을 통한 유저 생성은 /users/** 경로만 접근 가능
  - admin 계정은 모든 경로 가능

<br>

- endpoint
  - **[POST] /join**
  - **[POST] /login**
  - **[GET] /users/{email}**
  - **[PATCH] /users/{email}**
  - **[DELETE] /users/{email}**

---
# [POST] /join
- 회원가입
- 비밀번호는 패스워드  숫자, 문자, 특수문자 각각 1개 이상 포함, 8자리 이상

## Headers
- X


## Body
```
{
    "email":"jaewoo@naver.com",
    "password":"rldjr2!!!!",
    "age":22,
    "name":"jaewoos",
    "nationality":"kr",
    "gender":"man"
}
```

## Response
- 성공
  - 생성된 유저 반환 -  **status 201 created** 
```
{
    "id": 3,
    "email": "jaewoo836@naver.com",
    "name": "jaewoo",
    "age": 10,
    "nationality": "korea",
    "createAt": "2020-05-27T14:20:27.956",
    "updatedAt": "2020-05-27T14:20:27.956",
    "gender":"man",
    "roles": [
        "ROLE_USER"
    ]
}
```

- 실패
  - 유효하지 않은 값 , 비어있는 경우 - **400 Bad Request**
```
{
    "localDateTime": "2020-05-27T14:26:35.073",
    "message": "The value is not valid",
    "details": "uri=/join"
}
``` 
- 실패
  - 이메일이 이미 존재하는 경우 - **409 Conflict**
```
{
    "localDateTime": "2020-05-27T14:30:20.661",
    "message": "User already existing",
    "details": "uri=/join"
}
``` 
- 실패
  - 비밀번호 조합 실패 - **400 Bad Request**
```
{
    "localDateTime": "2020-05-27T14:31:22.151",
    "message": "Password not valid",
    "details": "uri=/join"
}
```

<br>
<br>

# [POST] /login
- 로그인
- 로그인 성공시 JWT 반환(헤더에 값을 넣고 사용해야 함)
## Headers
- X

## Body
```
{
    "email":"jaewoo@naver.com",
    "password":"rldjr2!!!!"
}
```

## Response
- 성공 - **200 OK**
```
{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWV3b29AbmF2ZXIuY29tIiwicm9sZXMiOlsiUk9MR ... "
}
```
- 실패
  - 이메일이 존재하지 않는 경우 - **404 Not Found**
```
{
    "localDateTime": "2020-05-27T14:39:04.778",
    "message": "Unsubscribed Email",
    "details": "uri=/login"
}
```
- 실패
  - 비밀번호가 일치하지 않는 경우 - **401 Unauthorized**
```
{
    "localDateTime": "2020-05-27T14:42:35.753",
    "message": "Invalid Password",
    "details": "uri=/login"
}
```


<br>
<br>

# [GET] /users/{email}
- 단일 유저 정보 조회
- 유저 email을 경로로 지정하여 값을 보내야함
- 유저는 자기 자신을 제외한 다른 유저 정보를 볼 수 없게 설계

## Headers
- 토큰을 헤더에 넣어서 보내야 인증이 처리됨
- 인증이 실패한 경우 Exception message가 반환됨
```
{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWV3b29AbmF2ZXIuY29tIiwicm9sZXMiOlsiUk9MR ... "
}
```
## Parameter
```
 ipAddress/users/{email} -- email 부분에 유저 email을 넣어서 보냄
```

## Body
- X

## Response
- 성공
  - ex) http://localhost:8181/users/jaewoo@naver.com 
  - **200 Ok**
  - 해당 유저 정보와 Update(PATCH), Delete(DELETE) 엔드포인트 제공
```
{
    "id": 5,
    "email": "jaewoo@naver.com",
    "name": "jaewoo",
    "age": 10,
    "nationality": "korea",
    "gender":"man",
    "createAt": "2020-05-27T14:35:55.128",
    "updatedAt": "2020-05-27T14:35:55.128",
    "roles": [
        "ROLE_USER"
    ],
    "_links": {
        "updateUser": {
            "href": "http://localhost:8181/users/jaewoo@naver.com"
        },
        "deleteUser": {
            "href": "http://localhost:8181/users/jaewoo@naver.com"
        }
    }
}
```

- 실패
  - 인증 오류 - **403 Forbidden**
```
{
    "timestamp": "2020-05-27T06:02:00.715+00:00",
    "status": 403,
    "error": "Forbidden",
    "message": "Access Denied",
    "path": "/users/jaewoo@naver.com"
}
```
- 실패
  - 유저가 존재하지 않는 경우 - **404 Not Found**
```
{
    "localDateTime": "2020-05-27T15:02:44.589",
    "message": "UserNotFoundException [jaewo2o@naver.com]",
    "details": "uri=/users/jaewo2o@naver.com"
}
```
- 실패
  - 요청한 유저와 요청한 email이 다른 경우(다른 유저 정보를 요청한 경우)
  - **400 Bad Request**
```
{
    "localDateTime": "2020-05-27T15:03:30.691",
    "message": "User not match",
    "details": "uri=/users/jaewoo68@naver.com"
}
```

<br>
<br>


# [PATCH] /users/{email}
- 단일 유저 정보 업데이트
- 현재 age, name, nationality 만 변경 가능
- 엔드포인트 사용시 위 3가지 정보는 변경되지 않더라도 기존의 값을 넣어서 호출해야 함

## Headers
- 기존 방식과 동일
```
{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWV3b29AbmF2ZXIuY29tIiwicm9sZXMiOlsiUk9MR ... "
}
```

## Parameter
```
 ipAddress/users/{email} -- email 부분에 유저 email을 넣어서 보냄
```

## Body
- 변경되지 않은 값도 넣어서 보내야함
```
{
    "age":"50",
    "nationality":"kr",
    "name":"newName"
}
```

## Response
- 성공
  - 반환 값 없음
  - 상태 코드만 보냄 - **200 OK**

- 실패
  - 유효하지 않은 값 or body값 누락 - **400 Bad Request**
```
{
    "localDateTime": "2020-05-27T15:12:50.896",
    "message": "The value is not valid",
    "details": "uri=/users/jaewoo@naver.com"
}
```

- 실패
  - 요청한 유저와 요청한 email이 다른 경우(다른 유저 정보를 요청한 경우)
  - **401 Unauthorized**
```
{
    "localDateTime": "2020-05-27T15:03:30.691",
    "message": "User not match",
    "details": "uri=/users/jaewoo68@naver.com"
}
```

- 실패
  - 유저가 존재하지 않는 경우 - **404 Not Found**
```
{
    "localDateTime": "2020-05-27T15:16:14.442",
    "message": "UserNotFoundException [jaewoo6833@naver.com]",
    "details": "uri=/users/jaewoo6833@naver.com"
}
```

<br>
<br>

# [DELETE] /users/{email}
- 유저 삭제
- 현재는 바로 삭제가 가능(추후 변경 예정)

## Headers
```
{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWV3b29AbmF2ZXIuY29tIiwicm9sZXMiOlsiUk9MR ... "
}
```

## Parameter
```
 ipAddress/users/{email} -- email 부분에 유저 email을 넣어서 보냄
```

## Body
- X

## Response
- 성공
  - 반환 값 없음, **200 OK**

- 실패
  - 유저가 존재하지 않는 경우 - **404 Not Found**
```
{
    "localDateTime": "2020-05-27T15:20:33.721",
    "message": "UserNotFoundException [jaewoo333@naver.com]",
    "details": "uri=/users/jaewoo333@naver.com"
}
```
- 실패
  - 요청한 유저와 요청한 email이 다른 경우(다른 유저 정보를 요청한 경우)
  - **401 Unauthorized**
```
{
    "localDateTime": "2020-05-27T15:03:30.691",
    "message": "User not match",
    "details": "uri=/users/jaewoo68@naver.com"
}
```










