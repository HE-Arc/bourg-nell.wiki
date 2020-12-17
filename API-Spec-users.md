# `/users-admin`

## `POST /users-admin`

Create user in the database, hash the given password

Check that email & name are unique
> **⚠ WARNING: To create an user with this route you need to already be logged in !**<br>
> This route is not the same as the /users/login route.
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
```
{
    [field]: string
}
```
### example error body :
```json
{
    "error": "user exists or name to long. max: 20 characters"
}
```
---
## `GET /users-admin/:id`

Get a specific user profile

### response

200 -> success
### example success body :
```json
{
    "user": user
}
```
400 -> error
```
{
    [field]: string
}
```
### example error body :
```json
{
    "message": "user <id> does not exist"
}
```

---

## `PATCH /users-admin/:id`

Update user informations. Admin users can update every user profile. A normal user can update only his own profile.

### request body

```json
{
    "username"?: string,
    "email"?: string,
    "password"?: string,
}
```
Those fields are optional. It's possible to update only one of them.

### response

200 -> success
### example success body :

```json
{
    "user": user
}
```


400 -> error
```
{
    [field]: string
}
```

### example error body

```json
{
    "message": "duplicate email or name to long. max: 20 characters"
}
```

---

## `DELETE /users-admin/:id`
Delete a specific user. Only admin can make this request
### response

200 -> success

### example success body :

```json
{
    "message": "user <id> deleted"
}
```

400 -> error
```
{
    [field]: string
}
```

### example error body

```json
{
    "message": "user <id> does not exist"
}
```