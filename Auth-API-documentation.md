# Authentication

## Create a new user

Request and response to create a user with the API

**URL** : `localhost:8080/public/auth/signup`

**Method** : `POST`

**Auth required** : YES (ADMIN credentials required)

### Success Response

**Code** : `200 OK`

**Content example**

```json
{
    {
    "username": "admin",
    "password": "adminpass"
}
```

## Log in

Request and response to login a user with username and password

**URL** : `localhost:8080/public/auth/login`

**Method** : `POST`

**Auth required** : NO

### Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "username": "admin",
    "token": "HIDDEN_TOKEN",
    "bearer": "Bearer",
    "authorities": [
        {
            "authority": "ADMIN_ROLE"
        }
    ]
}
```
