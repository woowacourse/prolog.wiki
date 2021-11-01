- [🖇 API 명세](https://api.prolog.techcourse.co.kr/) 
- [🖇 DEV-API 명세](https://dev-api.prolog.techcourse.co.kr/) 

## 회원 관리

### 사용자 정보 불러오기

**Request**

```markdown
GET /members/me HTTP/1.1
Content-Type: application/json; charset=UTF-8
Authorization : Bearer {accessToken} 
```

**Response**

```markdown
{
    member: {
    id: "int" ,
    nickname: "String",
    imageUrl: "String",
    role: "String"
    }
}
```

### 로그인 요청

**Request**

```markdown
POST /login/token HTTP/1.1
Content-Type: application/json; charset=UTF-8

{
    code: "String"
}
```

**Response**

```markdown
{
    accessToken: "String"
}
```

### 로그인 실패

**Response**

```markdown
HTTP/1.1 401 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 27 Dec 2020 04:32:26 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{
    "message": "로그인에 실패했습니다."
}
```

## 전체보기

### 전체 글 불러오기

GET response

```markdown
[
    {
        id: '',
        author: {
            id: '',
            nickname: '',
            image: ''
        }
        category: 'string'
        title: 'string',
        tags: ['string', 'string'],
    },
    ...
]
```

## 글 작성

### 카테고리 목록 불러오기

GET request

```markdown
[ 'string', 'string' ]
```

### 글 작성

POST request

```
Header : {
    token : 'addjfkl123addfda',
}
Body : [
    {
        id: '',
        category: 'string'
        title: 'string',
        tags: ['string', 'string'],
        content: 'string',
    },
    ...
]
```

### 개별 글을 불러오기

GET

```
request (ex. page/{:id})
```

response

```markdown
{
    id: '',
    author: {
        id: '',
        nickname: 'string',
        image: 'string'
    }
    issuedDate: 'Date'
    category: 'string'
    title: 'string',
    tags: ['string', 'string'],
    content: 'string',
}
```