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
  "data": {
    "email": "mustafa.hasturk@yandex.com",
    "fullName": "Mustafa Hastürk",
    "id": 22,
    "roleId": 0,
    "roleName": "Bağımsız"
  },
  "exception": null,
  "serviceCode": 0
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
https://mustafahasturk.com/api/getReportsOnMap?reportType=0

### Response
```json
{
    "serviceCode": 0,
    "data": [
     {
        "description": "Falanca sorunların giderilmesi gerek",
        "id": "4",
        "latitude": "40.990347",
        "longitude": "28.719055",
        "reportType": "Çevre Temizliği",
        "title": "Falanca title"
     },
     {
        "description": "Sokak lambaları sorunlu çalışmakta",
        "id": "15",
        "latitude": "40.994673",
        "longitude": "28.712522",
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

## getReportDetails
* GET Request
* URL params : reportId

### Request
https://mustafahasturk.com/api/getReportDetails?reportId=4

### Response
```json
{
    "serviceCode": 0,
    "data": [
     {
        "description": "Falanca sorunların giderilmesi gerek",
        "problemId": "4",
        "latitude": "40.990347",
        "longitude": "28.719055",
        "category": "Çevre Temizliği",
        "title": "Falanca title",
        "authorizedUser": "falanca kisi",
        "city": "İstanbul", 
        "district": "Avcılar",
        "fullname": "Mustafa Hasturk", 
        "neighborhood": "Falanca Mahallesi",
        "state": "Görülmedi", 
        "createdDate": "18-03-2016",
        "updatedDate": "25-03-2016",
        "imageUrl": "falancaadres.jpg"
     }
    ],
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```
## sendReport
* POST Request
* No URL params

### Request
```json
{
    "email": "normal@info.com",
    "password": "1234",
    "neighborhood": 1,
    "longitude": 28.714455,
    "latitude": 40.995466,
    "locationDetail": "falanca sokak",
    "title": "Elektrik direği problemi",
    "description": "Sokağın ortasında bulunan elektrik direği arızalı",
    "category": 1,
    "imageUrl": "falancaadres.jpg"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "authorizedUser": null,
        "category": "Elektrik",
        "city": "İstanbul",
        "createdDate": "05-05-2016",
        "description": "Sokağın ortasında bulunan elektrik direği arızalı",
        "district": "Avcılar",
        "fullname": "Engin Işık",
        "imageUrl": "falancaadres.jpg",
        "latitude": 40.995466,
        "longitude": 28.714455,
        "neighborhood": "Üniversite Mahallesi",
        "problemId": 38,
        "state": "Görülmedi",
        "title": "Elektrik direği problemi",
        "updatedDate": null
    },
    "exception": null
    }
}
```