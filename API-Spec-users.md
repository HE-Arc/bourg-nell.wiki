## `/users-admin`

### `POST api/users-admin`

Create user in database, hash password

Check that email & name are unique

#### request body

```
{
    name: string
    email: string
    password: string
}
```

#### response

204 -> success

400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "username": "user foo already exists"
}
```

## `api/users-admin/:id`

### `GET api/users-admin/:id`

Get user informations

#### response

200 -> success

404 -> User doesn't exists

```
{
    id: string,
    username: string,
    friends: string[]
}
```

<hr/>

### `PATCH api/users-admin/:id`

Patch user informations

#### request body

```
{
    username?: string
    email?: string
    password?: string
}
```

#### response

204 -> success

400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "username": "user foo already exists"
}
```

<hr/>

### `DELETE api/users-admin/:id`

Delete user

#### response

204 -> success

401 -> if not connected

403 -> if user connected != :id