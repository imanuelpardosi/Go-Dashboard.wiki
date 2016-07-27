Welcome to the Go-Dashboard wiki!


# Authentication API
[Back to API Doc](home)

Everything regarding user authentication.

> **Note** This endpoint below don't require Authorization header 

## Endpoint

### POST api/v1/auth/login


#### Parameters
| Name | Type | Description |
| ---- | ---- | ----------- |
| email | string | Email of the admin |
| password | string | Password of the admin |

#### Examples
```
curl -XPOST http://curator-api.id.kurioapps.com/auth/login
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
```