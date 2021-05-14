## 헤더

### 사용자 정보 불러오기

GET

response

```markdown
{
    id: '' ,
    nickname: '',
    image: '',
}
```

### 로그인요청

POST

request

(github 인증 토큰)

```json
{
    accessToken: 'string',
}
```

response

```json
{
    accessToken: 'string',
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