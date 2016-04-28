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
    "city": "34",
    "district": "3"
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
        "phone": "5430011234",
        "institution": "Bağımsız"
    },
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```

## getReportsOnMap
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
    "data": [
     {
        "description": "Falanca sorunların giderilmesi gerek",
        "id": "4",
        "latitude": "40.990347",
        "longtitude": "28.719055",
        "reportType": "Çevre Temizliği",
        "title": "Falanca title"
     },
     {
        "description": "Sokak lambaları sorunlu çalışmakta",
        "id": "15",
        "latitude": "40.994673",
        "longtitude": "28.712522",
        "reportType": "Elektrik",
        "title": "Sokak Lambaları Sorunu"
     }
    ],
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```