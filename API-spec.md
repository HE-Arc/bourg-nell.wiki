# API Documentation

## `api/users`

### `POST api/users`

Create user in database, hash password

Check that email is unique

#### request body

```
{
    username: string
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

## `api/users/:id`

### `GET api/users/:id`

Get user informations

#### response

200 -> success

404 -> User doesn't exists

```
{
    id: string,
    username: string
}
```

<hr/>

### `PATCH api/users/:id`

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

### `PUT api/users/:id`

Put user informations

#### request body

```
{
    username: string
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

<hr/>

### `DELETE api/users/:id`

Delete user

#### response

204 -> success

401 -> if not connected

403 -> if user connected != :id

<hr>

## `api/games`

### `POST api/games`

Create a game

#### request body

```
{
    user1: string
    user1: string
    user1: string
    user1: string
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

## `api/users/:id`

### `GET api/users/:id`

Get user informations

#### response

200 -> success

404 -> User doesn't exists

```
{
    id: string,
    username: string
}
```

<hr/>

### `PATCH api/users/:id`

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

### `PUT api/users/:id`

Put user informations

#### request body

```
{
    username: string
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

<hr/>

### `DELETE api/users/:id`

Delete user

#### response

204 -> success

401 -> if not connected

403 -> if user connected != :id




