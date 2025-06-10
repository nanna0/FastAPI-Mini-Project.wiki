## ✅ 1. API 엔드포인트 설계 개요

|엔드포인트 | 메서드 | 설명 | 인증 필요
|-- | -- | -- | --
/register | POST | 사용자 회원가입 | ❌
/login | POST | 사용자 로그인 → JWT 발급 | ❌
/me | GET | 현재 로그인된 사용자 정보 확인 | ✅
/chat | POST | 사용자의 질문을 받고, GPT 응답을 반환 | ✅
/history | GET | 사용자의 대화 기록 목록 | ✅
/history/{id} | GET | 특정 대화 내용 확인 | ✅

## ✅ 2. 각 엔드포인트 상세 스펙
### 🔐 /register - 회원가입
- Method: POST
- Body:
``` 
json
{
  "username": "nanna",
  "password": "1234"
}
```

### 🔐 /login - 로그인 (JWT 발급)
- Method: POST
- Body:
```
json
{
  "username": "nanna",
  "password": "1234"
}
```

- response:
```
json
{
  "username": "nanna",
  "password": "1234"
}
```


### 👤 /me - 사용자 정보 확인
- Method: GET
- Header: Authorization: Bearer <JWT>
- Response:
```
json
{
  "id": 1,
  "username": "nanna"
}
```

### 💬 /chat - 채팅 요청
- Method: POST
- Header: Authorization: Bearer <JWT>
- Body:
```
{
  "message": "오늘 날씨 어때?"
}
```
- Response:
```
{
  "message": "오늘 날씨 어때?"
}
```

### 📝 /history - 대화 목록 불러오기
- Method: GET
- Header: Authorization: Bearer <JWT>
- Response:
```[
  {"id": 1, "timestamp": "2025-06-10T14:00", "preview": "오늘 날씨 어때?"},
  {"id": 2, "timestamp": "2025-06-11T10:30", "preview": "영화 추천해줘"}
]
```

### 🗂 /history/{id} - 특정 대화 상세 조회
- Method: GET
- Header: Authorization: Bearer <JWT>
- Response:
```
{
  "id": 1,
  "messages": [
    {"role": "user", "text": "오늘 날씨 어때?"},
    {"role": "assistant", "text": "맑고 따뜻합니다!"}
  ]
}
```