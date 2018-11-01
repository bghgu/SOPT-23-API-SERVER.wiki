# Auth

## 회원 가입

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | /api/users | 회원 가입 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```
{
    "email": "bghgu@naver.com",
    "password": "1234",
    ""
}
```

### 응답 바디

#### 회원 조회 성공

```json
{
    "status": 200,
    "message": "Success Find User",
    "data": {
        "userIdx": 1,
        "email": "bghgu@naver.com",
        "name": "배다슬"
    }
}
```
#### 회원 조회 실패

```json
{
    "status": 404,
    "message": "Not Find User",
    "data": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "INTERNAL_SERVER_ERROR",
    "data": null
}
```
------
## 로그인

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | /api/login | 로그인    |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email": "bghgu@naver.com",
    "password": "1234"
}
```

### 응답 바디

#### 로그인 성공

```json
{
    "status": 200,
    "message": "Login Success",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJEb0lUU09QVCIsInVzZXJfaWR4IjoxfQ.5lCvAqnzYP4-2pFx1KTgLVOxYzBQ6ygZvkx5jKCFM08"
    }
}
```
#### 로그인 실패

```json
{
    "status": 400,
    "message": "Login Fail",
    "data": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "INTERNAL_SERVER_ERROR",
    "data": null
}
```
------

## 로그아웃

| 메소드 | 경로        | 짧은 설명 |
| ------ | ----------- | --------- |
| POST   | /api/logout | 로그인    |

### 요청 헤더

```
Content-Type: application/json
```

### 응답 바디

#### 로그아웃 성공

```json
{
    "status": 200,
    "message": "Logout Success",
    "data": "null"
}
```

#### 로그아웃 실패

```json
{
    "status": 400,
    "message": "Login Fail",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "INTERNAL_SERVER_ERROR",
    "data": null
}
```
------