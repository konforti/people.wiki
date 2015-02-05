# API Endpoint
```bash
http://localhost:3000/api/
```

# Authentication
Example Request:
```bash
$ curl http://localhost:3000/api/v1/persons/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```
_Use your secret_key from the  confog.js file._
_CURL uses the -u flag to pass basic auth credentials (adding a colon after your API key will prevent it from asking you for a password)._

# METHODS
## Persons
### _List all persons_
***

**Definition**
```bash
GET http://localhost:3000/api/v1/persons/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/ \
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

### _Retrieve a person_
***

**Definition**
```bash
GET http://localhost:3000/api/v1/persons/:id/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/54c0f152615af0970ae143a4/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```

**Example Response**
```js
{
    "_id": "54c0f152615af0970ae143a4",
    "email": "john@email.com",
    "isActive": "yes",
    "resetPasswordExpires": "",
    "resetPasswordToken": "",
    "username": "john",
    "search": [
        "john",
        "john@email.com"
    ],
    "timeCreated": "2015-01-27T14:07:44.647Z",
    "verificationToken": "",
    "isVerified": "",
    "notes": [
        {
            "_id": "54c238dbb64d8f3253b566ef",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:04:43.523Z",
                "name": "admin"
            },
            "data": "Very important note"
        },
        {
            "_id": "54c238f6b64d8f3253b566f0",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:05:10.239Z",
                "name": "admin"
            },
            "data": "Don't forget"
        }
    ],
    "statusLog": [],
    "status": {
        "name": "Happy"
    },
    "roles": [
        {
            "_id": "editor",
            "name": "Editor"
        },
        {
            "_id": "writer",
            "name": "writer"
        }
    ]
}
```

### _Retrieve current user_
***

**Definition**
```bash
GET http://localhost:3000/api/v1/persons/current/:sid/
```
_sid = session ID name: **people_sid** from cookies._
_Be sure to encode the sid value in the request._

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/current/Tb5sXrRcsWziYaghhn6Ltyl2CGzLDZVK/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```

**Example Response**
```js
{
    "_id": "54c0f152615af0970ae143a4",
    "email": "john@email.com",
    "isActive": "yes",
    "resetPasswordExpires": "",
    "resetPasswordToken": "",
    "username": "john",
    "search": [
        "john",
        "john@email.com"
    ],
    "timeCreated": "2015-01-27T14:07:44.647Z",
    "verificationToken": "",
    "isVerified": "",
    "notes": [
        {
            "_id": "54c238dbb64d8f3253b566ef",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:04:43.523Z",
                "name": "admin"
            },
            "data": "Very important note"
        },
        {
            "_id": "54c238f6b64d8f3253b566f0",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:05:10.239Z",
                "name": "admin"
            },
            "data": "Don't forget"
        }
    ],
    "statusLog": [],
    "status": {
        "name": "Happy"
    },
    "roles": [
        {
            "_id": "editor",
            "name": "Editor"
        },
        {
            "_id": "writer",
            "name": "writer"
        }
    ]
}
```

### _Update a person_
***

**Definition**
```bash
PUT http://localhost:3000/api/v1/persons/:id/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/54c0f152615af0970ae143a4/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2: \
   -d isActive="no"
```

**Example Response**
```js
{
    "_id": "54c0f152615af0970ae143a4",
    "email": "john@email.com",
    "isActive": "no",
    "resetPasswordExpires": "",
    "resetPasswordToken": "",
    "username": "john",
    "search": [
        "john",
        "john@email.com"
    ],
    "timeCreated": "2015-01-27T14:07:44.647Z",
    "verificationToken": "",
    "isVerified": "",
    "notes": [
        {
            "_id": "54c238dbb64d8f3253b566ef",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:04:43.523Z",
                "name": "admin"
            },
            "data": "Very important note"
        },
        {
            "_id": "54c238f6b64d8f3253b566f0",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:05:10.239Z",
                "name": "admin"
            },
            "data": "Don't forget"
        }
    ],
    "statusLog": [],
    "status": {
        "name": "Happy"
    },
    "roles": [
        {
            "_id": "editor",
            "name": "Editor"
        },
        {
            "_id": "writer",
            "name": "writer"
        }
    ]
}
```

### _Update a person fields_
***

**Definition**
```bash
PUT http://localhost:3000/api/v1/persons/:id/fields/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/54c0f152615af0970ae143a4/fields/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2: \
   -d lastName="lennon"
```

**Example Response**
```js
{
    "record": {
        "_id": "54c0f152615af0970ae143a4",
        "email": "john@email.com",
        "isActive": "no",
        "resetPasswordExpires": "",
        "resetPasswordToken": "",
        "username": "john",
        "search": [
            "john",
            "john@email.com"
        ],
        "timeCreated": "2015-01-27T14:07:44.647Z",
        "verificationToken": "",
        "isVerified": "",
        "notes": [
            {
                "_id": "54c238dbb64d8f3253b566ef",
                "userCreated": {
                    "id": "54c0f152615af0970ae143a4",
                    "time": "2015-01-23T12:04:43.523Z",
                    "name": "admin"
                },
                "data": "Very important note"
            },
            {
                "_id": "54c238f6b64d8f3253b566f0",
                    "userCreated": {
                    "id": "54c0f152615af0970ae143a4",
                    "time": "2015-01-23T12:05:10.239Z",
                    "name": "admin"
                },
                "data": "Don't forget"
            }
        ],
        "statusLog": [],
        "status": {
            "name": "Happy"
        },
        "roles": [
            {
                "_id": "editor",
                "name": "Editor"
            },
            {
                "_id": "writer",
                "name": "writer"
            }
        ]
    },
    "fields": [
        {
            "key": "firstName",
            "name": "First Name",
            "value": "John"
        },
        {
            "key": "lastName",
            "name": "Last Name",
            "value": "Lennon"
        }
    ]
}
```
### _Assign a role to a user_
***

**Definition**
```bash
POST http://localhost:3000/api/v1/persons/:id/roles/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/54c0f152615af0970ae143a4/roles/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2: \
   -d role="editor"
```

**Example Response**
```js
{
    "_id": "54c0f152615af0970ae143a4",
    "email": "john@email.com",
    "isActive": "no",
    "resetPasswordExpires": "",
    "resetPasswordToken": "",
    "username": "john",
    "search": [
        "john",
        "john@email.com"
    ],
    "timeCreated": "2015-01-27T14:07:44.647Z",
    "verificationToken": "",
    "isVerified": "",
    "notes": [
        {
            "_id": "54c238dbb64d8f3253b566ef",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:04:43.523Z",
                "name": "admin"
            },
            "data": "Very important note"
        },
        {
            "_id": "54c238f6b64d8f3253b566f0",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:05:10.239Z",
                "name": "admin"
            },
            "data": "Don't forget"
        }
    ],
    "statusLog": [],
    "status": {
        "name": "Happy"
    },
    "roles": [
        {
            "_id": "editor",
            "name": "Editor"
        },
        {
            "_id": "writer",
            "name": "writer"
        }
    ]
}
```

### _Remove a role from a user_
***

**Definition**
```bash
DELETE http://localhost:3000/api/v1/persons/:id/roles/:role/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/persons/54c0f152615af0970ae143a4/roles/writer/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2: \
   -X DELETE
```

**Example Response**
```js
{
    "_id": "54c0f152615af0970ae143a4",
    "email": "john@email.com",
    "isActive": "no",
    "resetPasswordExpires": "",
    "resetPasswordToken": "",
    "username": "john",
    "search": [
        "john",
        "john@email.com"
    ],
    "timeCreated": "2015-01-27T14:07:44.647Z",
    "verificationToken": "",
    "isVerified": "",
    "notes": [
        {
            "_id": "54c238dbb64d8f3253b566ef",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:04:43.523Z",
                "name": "admin"
            },
            "data": "Very important note"
        },
        {
            "_id": "54c238f6b64d8f3253b566f0",
            "userCreated": {
                "id": "54c0f152615af0970ae143a4",
                "time": "2015-01-23T12:05:10.239Z",
                "name": "admin"
            },
            "data": "Don't forget"
        }
    ],
    "statusLog": [],
    "status": {
        "name": "Happy"
    },
    "roles": [
        {
            "_id": "editor",
            "name": "Editor"
        }
    ]
}
```

## Roles
### _List all roles_
***

**Definition**
```bash
GET http://localhost:3000/api/v1/roles/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/roles/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```

**Example Response**
```js
{
    "data": [
        {
            "_id": "root",
            "name": "Root"
        },
        {
            "_id": "writer",
            "name": "writer"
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
        "name": "",
        "limit": 20,
        "page": 1,
        "sort": "_id"
    }
}
```

### _Retrieve existing role_
***

**Definition**
```bash
GET http://localhost:3000/api/v1/roles/:rid/
```

**Example Request**
```bash
$ curl http://localhost:3000/api/v1/roles/editor/ \
   -u sk_A6D8FC87413B789E4E9E86FAC43A2:
```

**Example Response**
```js
{
    "_id": "editor",
    "permissions": ["can edit post"],
    "name": "editor"
}
```