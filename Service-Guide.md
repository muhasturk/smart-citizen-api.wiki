# API Documentation

## memberLogin
* API Status: ✅
* Implemented ✅
* POST Request
* No URL params

### Request
http://smart-citizen.mustafahasturk.com/memberLogin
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
* API Status: ✅
* Implemented ✅
* POST Request
* No URL params

### Request
http://smart-citizen.mustafahasturk.com/memberSignUp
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
  "data": {
    "email": "noamadd@nfo.sm",
    "fullName": "Mustafa Hasturk",
    "id": 34,
    "password": "12sss4",
    "roleId": 0,
    "roleName": "Bağımsız"
  },
  "exception": null,
  "serviceCode": 0
}
```

## /getUnorderedReportsByType?reportType=0
* API Status: ✅
* Implemented ✅
* GET Request
* URL Params: reportType

### Request 
http://smart-citizen.mustafahasturk.com/getUnorderedReportsByType?reportType=0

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
        "type": "Çevre Temizliği",
        "typeId": 3,
        "title": "Falanca title"
     },
     {
        "description": "Sokak lambaları sorunlu çalışmakta",
        "id": "15",
        "latitude": "40.994673",
        "longitude": "28.712522",
        "type": "Elektrik",
        "typeId": 2,
        "title": "Sokak Lambaları Sorunu"
     }
    ],
    "exception": null
}
```
## getReportsByType?reportType=0
* API Status: ✅
* Implemented ✅
* GET Request
* URL params : reportType
* if there is no params, then result is same reportType=0

### Request
http://smart-citizen.mustafahasturk.com/getReportsByType?reportType=0

### Response
```json
{
    "serviceCode": 0, 
    "data": {
        "elektrik": [
        {
            "title": "Falanca title",
            "description": "Falanca sorunların giderilmesi gerek",
            "id": "4",
            "status": "Yeni",
            "statusId": 0,
            "count": 10
        },
        {
            "title": "Falanca title",
            "description": "Falanca sorunların giderilmesi gerek",
            "id": "4",
            "status": "Onaylı",
            "statusId": 1,
            "count": 10
        }
        ],
        "su": [
         {
            "title": "Falanca title",
            "description": "Falanca sorunların giderilmesi gerek",
            "id": "4",
            "status": "Tamamlandı",
            "statusId": 2,
            "count": 10
        }
        ]
    },
    "exception": null
}
```

## getReportDetailsById
* API Status: ✅
* Not Implemented ❌
* GET Request
* URL params : reportId

### Request
http://smart-citizen.mustafahasturk.com/getReportDetailsById?reportId=4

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
        "statusId": 1, 
        "status": "Görülmedi",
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
* API Status ✅
* Not Implemented ❌
* POST Request

http://smart-citizen.mustafahasturk.com/sendReport

### Request
All fields must.
```json
{
    "email": "normal@info.com",
    "password": "1234",
    "longitude": 28.714455,
    "latitude": 40.995466,
    "title": "Elektrik direği problemi",
    "description": "Sokağın ortasında bulunan elektrik direği arızalı",
    "categoryId": 1,
    "imageUrl": "https://aws.com/"
}
```

### Response
```json
{
    "serviceCode": 0,
    "data": {
        "authorizedUser": null,
        "category": "Elektrik",
        "categoryId": 1,
        "city": "İstanbul",
        "createdDate": "05-05-2016",
        "createdBy": "Engin",
        "createdById": "user id who is report this report",
        "description": "Sokağın ortasında bulunan elektrik direği arızalı",
        "district": "Avcılar",
        "imageUrl": "falancaadres.jpg",
        "latitude": 40.995466,
        "longitude": 28.714455,
        "neighborhood": "Üniversite Mahallesi",
        "reportId": 38,
        "title": "Elektrik direği problemi",
        "status": "New, Accepted, Working or Done",
        "statusId": "0, 1, 2 or 3",
        "count": 0
    },
    "exception": null
}
```
## getReportsByUserId
* API Status: ✅
* Not Implemented ❌
* GET Request
* URL params : userId

### Request
http://smart-citizen.mustafahasturk.com/getReportsByUserId?userId=23

### Response
```json
{
  "data": {
    "0": {},
    "1": {
      "category": "Elektrik",
      "categoryId": 1,
      "count": 10,
      "description": "Sokağın başındaki elektrik direğinin ışığı yanmıyor",
      "id": 10,
      "imageUrl": "https://s3-us-west-2.amazonaws.com/smart-citizen/6B31782C-26E6-41FA-978F-543C062BB6BF-1968-000001C22F5451E1.png",
      "status": "Accepted",
      "statusId": 1,
      "title": "Elektrik Direği Işığı"
    },
    "2": {
      "category": "Elektrik",
      "categoryId": 1,
      "count": 15,
      "description": "Sokağın ortasında bulunan elektrik direği arızalı",
      "id": 38,
      "imageUrl": "https://s3-us-west-2.amazonaws.com/smart-citizen/6B31782C-26E6-41FA-978F-543C062BB6BF-1968-000001C22F5451E1.png",
      "status": "Working",
      "statusId": 2,
      "title": "Elektrik direği problemi"
    },
    "3": {
      "category": "Kanalizasyon",
      "categoryId": 3,
      "count": 15,
      "description": "Sokakta kanalizasyon tıkandı. Logar kapağını üzerinden su taşıyor",
      "id": 39,
      "imageUrl": "https://s3-us-west-2.amazonaws.com/smart-citizen/6B31782C-26E6-41FA-978F-543C062BB6BF-1968-000001C22F5451E1.png",
      "status": "Done",
      "statusId": 3,
      "title": "Kanalizasyon tıkalı"
    }
  },
  "exception": null,
  "serviceCode": 0
}
```

## voteReport
* API Status ✅
* Not Implemented ❌
* POST Request

http://smart-citizen.mustafahasturk.com/voteReport

### Request
All fields must.
```json
{
    "email": "iskengin@gmail.com",
    "password": "12345",
    "problemId" : 4,
    "assent": "0 or 1"
}
```

### Response
```json
{
  "data": null,
  "exception": null,
  "serviceCode": 0
}
```
## authorizedReaction
* API Status ✅
* Not Implemented ❌
* POST Request

http://smart-citizen.mustafahasturk.com/authorizedReaction

### Request
All fields must.
```json
{
    "email": "iskengin@gmail.com",
    "password": "12345",
    "reportId" : 4,
    "type": "2 or 3"
}
```

### Response
```json
{
  "data": null,
  "exception": null,
  "serviceCode": 0
}
```