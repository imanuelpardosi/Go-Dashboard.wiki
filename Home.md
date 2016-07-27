Welcome to the Go-Dashboard wiki!

# Authentication API

Everything regarding user authentication.

> **Note** This endpoint below don't require Authorization header 

## Endpoint

### POST api/v1/auth/login


#### Parameters
| Name | Type | Description |
| ---- | ---- | ----------- |
| email | string | Email |
| password | string | Password |

#### Examples
```
curl -XPOST http://localhost:8000/api/v1/auth/login
{
    "email" : "nuel@example.com",
    "password" : "secret123",
}
```

#### Response
```json
{
  "error": false,
  "message": {
    "id": 1,
    "name": "Imanuel Pardosi",
    "email": "nuel@example.com",
    "phone": "082267610077",
    "occupation": "Back-End Developer",
    "password": "$2y$10$RguwhX69C9ZPBDn5nd8gjuEmjcWJa/XWxU3dbK2/ReydaERxsEiri",
    "created_at": "2016-07-26 11:13:11",
    "updated_at": "2016-07-26 11:13:11"
  }
}
```

# Registration API

## Endpoint

### POST api/v1/register

#### Examples
```
curl -XPOST http://localhost:8000/api/v1/register
{
    "name" : "Imanuel",
    "email" : "nuel@example.com",
    "phone" : "082267610077",
    "occupation" : "Back End Developer",
    "password" : "secret123"
}
```

#### Response
```json
{
  "error": false,
  "message": "Registration successfully"
}
```


# Get All Users

## Endpoint

### GET api/v1/users

#### Examples
```
curl -XGET http://localhost:8000/api/v1/users

```

#### Response
```json
{
  "error": false,
  "message": "Get all users success",
  "data": [
    {
      "id": 1,
      "name": "Imanuel Pardosi",
      "email": "nuel@example.com",
      "phone": "082267610077",
      "occupation": "Back-End Developer",
      "created_at": 1469531591,
      "updated_at": 1469531591
    },
    {
      "id": 2,
      "name": "Dwi",
      "email": "dwi@example.com",
      "phone": "082267610000",
      "occupation": "Android Dev",
      "created_at": 1469592450,
      "updated_at": 1469592450
    }
  ]
}
```

# Get User by ID

## Endpoint

### GET api/v1/user/{id}

#### Examples
```
curl -XGET http://localhost:8000/api/v1/user/1

```

#### Response
```json
{
  "error": false,
  "message": "Get all users success",
  "data": [
    {
      "id": 1,
      "name": "Imanuel Pardosi",
      "email": "nuel@example.com",
      "phone": "082267610077",
      "occupation": "Back-End Developer",
      "created_at": 1469531591,
      "updated_at": 1469531591
    }
  ]
}
```

## Testing Documentation
To ensure all endpoints and functions on this project run proper expectation, Go-Dashboard use phpunit.
Use this command to run php unit:
```
c:\xampp\htdocs\Go-Dashboard> phpunit
```

Here are List of test case on curator API:

| Test Case | Class Test | Description |
| ---- | ---- | ----------- |
| testDisplaysRegistrationForm| - | Ensure route is right |
| testNewUserRegistration| User Repository | Ensure form registration is good |
| testCreate| User Repository | Ensure user is inserted to database |

```