 > **⚠ WARNING: Thoses routes don't work**

## `api/invites`

### `POST api/invites`

Create a friend invite

#### request body

```
{
    email: string
}
```

#### response

204 -> success

401 -> not connected

### `GET api/invites`

Get friend invites list

#### response

401 -> not connected

200 -> success

List of users that sent an invitation

```
string[]
```

## `api/invites/:id`

### `GET api/invites/:requesterId`

Accept user invitation

#### response

204 -> success

401 -> not connected

404 -> invitation doesn't exist

<hr/>

### `DELETE api/invites/:requesterId`

Decline user invitation

#### response

204 -> success

401 -> not connected

404 -> invitation doesn't exist
