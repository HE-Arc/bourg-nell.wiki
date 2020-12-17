
# `/users`
## User authentification system
## `POST /users/create`
Create user in the database, hash the input password.

Check that email & name are unique.

### request body
```json
{
    "name": string,
    "email": string,
    "password": string
}
```
### response
### example success body :
200 -> success

```json
{
    "user": user
}
```

400 -> error
### example error body :
```json
{
    "error": "user exists or name to long. max: 20 characters"
}
```

## `POST /users/login`

Logs a known user in

### request body

```json
{
    "email": string,
    "password": string
}
```

### response
200 -> success
### example success body :
```json
{
    "token": string
}
```

400 -> bad credentials

### example error body :
```json
{
    "error": "invalid credentials"
}
```

## `POST /users/logout`

Logs a user out. The user needs to be logged in before sending this request. Need an authenticated user.

### response
200 -> success
### example success body :
```json
{
    "message": "logout"
}
```

400 -> error

### example error body :
```json
{
    "error": "invalid token"
}
```

## `GET /users/me`

Return the current logged-in user. Need an authenticated user.

### response body
200 -> success

### example success body :
```json
{
    "me": user
}
```

400 -> error
### example error body :
```json
{
    "error": "invalid token"
}
```



