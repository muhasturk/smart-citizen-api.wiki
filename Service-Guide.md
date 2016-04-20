# API Documentation

## Login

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
        "surname": "Hastürk",
        "email": "normal@info.com",
        "password": "Hashed value"
    },
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```

## SignUp

### Request
```json
{
    "fullName": "Mustafa Hasturk",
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
        "surname": "Hastürk",
        "email": "normal@info.com",
        "password": "Hashed value"
    },
    "exception": {
        "exceptionCode" : 1,
        "exceptionMessage": "Default message from backend"
    }
}
```