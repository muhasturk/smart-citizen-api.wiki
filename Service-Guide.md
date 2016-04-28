# API Documentation

## memberLogin
* POST Request
* No URL params

### Request
```json
{
    "email": "normal@info.com",
    "password": "1234"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "name": "Mustafa",
        "surname": "Hasturk",
        "email": "normal@info.com",
        "password": "Hashed value",
        "city": "Istanbul",
        "district": "Uskudar",
        "institution": "Falanca Belediyesi",
        "phone": "5430011234"
    },
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```

## memberSignUp
* POST Request
* No URL params

### Request
```json
{
    "name": "Mustafa",
    "surname": "Hasturk",
    "email": "normal@info.com",
    "password": "1234",
    "phone": "5430011234",
    "city": "Istanbul",
    "district": "Uskudar"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "name": "Mustafa",
        "surname": "Hasturk",
        "email": "normal@info.com",
        "password": "Hashed value",
        "city": "Istanbul",
        "district": "Uskudar",
        "phone": "5430011234"
    },
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```