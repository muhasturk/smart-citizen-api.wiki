# API Documentation

## memberLogin
* POST Request
* No URL params

### Request
```json
{
    "email": "normal@info.com",
    "password": "1234",
    "deviceToken": "unique_long_device_token"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "fullname": "Mustafa Hasturk",
        "email": "normal@info.com",
        "institution": 0,
    },
    "exception": null
}
```

## memberSignUp
* POST Request
* No URL params

### Request
```json
{
    "fullname": "Mustafa Hasturk",
    "email": "normal@info.com",
    "password": "1234"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "fullname": "Mustafa Hasturk",
        "email": "normal@info.com",
        "institution": 0
    },
    "exception": null
    }
}
```

## getReportsOnMap
* GET Request
* URL params : reportType
* if there is no params, then result is same reportType=0

### Request
https://mustafahasturk.com/api/v1/getReportsOnMap?reportType=0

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