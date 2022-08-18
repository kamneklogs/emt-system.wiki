# Avatars

## Create a new user

Request and response to create a user with the API

**URL** : `localhost:8080/public/auth/signup`

**Method** : `POST`

**Auth required** : YES (ADMIN credentials)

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
