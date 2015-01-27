## API
### API Endpoint
http://localhost:3000/api/

### Authentication
Example Request:
```bash
$ curl http://localhost:3000/api/v1/people \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```
_Use your secret_key from the  confog.js file._
_CURL uses the -u flag to pass basic auth credentials (adding a colon after your API key will prevent it from asking you for a password)._

## METHODS
### People
**Definition**
```bash
http://localhost:3000/api/v1/people
```bash

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/people \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```

**Example Response**
```js
{
    "data": [
        {
            "_id": "54c0f152615af0970ae143a4",
            "email": "john@email.com",
            "isActive": "yes",
            "username": "john"
        },
        {
            "_id": "54c0f1b19a0a58095d12fb17",
            "email": "paul@email.com",
            "isActive": "yes",
            "username": "paul"
        }
    ],
    "pages": {
        "current": 1,
        "prev": 0,
        "hasPrev": false,
        "next": 0,
        "hasNext": false,
        "total": 1
    },
    "items": {
        "begin": 1,
        "end": 2,
        "total": 2
    },
    "filters": {
        "username": "",
        "limit": 20,
        "page": 1,
        "sort": "_id"
    }
}
```