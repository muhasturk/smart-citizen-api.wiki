## `serviceCode`

* Must be '0' if everything is ok.
* Must be '1' if service did not work properly.

## `exception` Dictionary
* Must be empty if `serviceCode` is set '1'
* exception has two member. First `exceptionCode` and last one is `exceptionMessage`

If serviceCode is 1, `data` key should return `JSON.null`

### Example

##### Successful Response
```json
{
    "serviceCode": 0,
    "data": {
        "name": "Mustafa",
        "surname": "Hastürk",
        "email": "normal@info.com",
        "password": "Hashed value"
    },
    "exception": null
}
```

##### Unsuccessful Response
```json
{
    "serviceCode": 1,
    "data": null,
    "exception": {
        "exceptionCode" : 5,
        "exceptionMessage": "There is no user with email 'normal@info.con'"
    }
}
```