# User authentification system

### `POST api/users/create`

Create a user

#### request body

```
{
    "name": string,
    "email": string,
    "password": string
}
```
#### response

200 -> success

```json
{
    "user": {
        "name": string,
        "email": string,
        "updated_at": string,
        "created_at": string,
        "id": int
    }
}
```

### `POST api/users/login`

Logs a known user in

#### request body

```
{
    "email": string,
    "password": string
}
```

#### response

200 -> success

```
{
    "token": string
}
```


### `POST api/users/logout`

Logs a user out. The user needs to be logged in before sending this request.

#### request body

```
{
    "email": string,
    "password": string
}
```

### `GET api/users/me`

Return the current logged-in user. Of course, a user needs to be logged-in to send this request.

### response body
```
{
    "name": string,
    "email": string,
    "profilepicturepath": string,
}
```


