# Login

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
