# `/games`

## `POST /games`

Create a game. Need an authenticated admin user.

### request body

```json
{
    "player1": string,
    "player2": string,
    "player3": string,
    "player4": string,
    "scorelimit": integer
}
```

### response
### example success body :
200 -> success

```json
{
    "game": game
}
```

400 -> error append
```json
{
    "error" : string
}
```

### example error body :

```json
{
    "error": "missing parameter(s)"
}
```
---
## ` GET /games/by-user/:userId`

Get games played by a specific user. Need an authenticated user.

### response

200 -> success
### example success body :
```json
{
"games": [{
    "gameid": integer,
    "player1": user,
    "player2": user,
    "player3": user,
    "player4": user,
    "scorelimit": integer,
    "scoreteam1": integer,
    "scoreteam2": integer,
    "gamestate": integer,
    "created_at": string,
    "updated_at": string
    },
    {
    ...
    }]
}
```
400 -> errors
```json
{
    "[field]": string
}
```

### example error body

```json
{
    "message": "user <userId> does not exist"
}
```
---
## `GET /games/:id`

Get game infos. Need an authenticated user.

### response

200 -> success
### example success body :
```json
{
    "gameid": integer,
    "player1": user,
    "player2": user,
    "player3": user,
    "player4": user,
    "scorelimit": integer,
    "scoreteam1": integer,
    "scoreteam2": integer,
    "gamestate": integer,
    "created_at": string,
    "updated_at": string
}
```

400 -> Game doesn't exist

```json
{
    "[field]": string
}
```
### example error body :

```json
{
    "message": "game <id> does not exist"
}
```

---

## `PATCH /games/:id`

Patch game informations. Need an authenticated admin user.

### request body :

```json
{
    "scoreteam1"?: integer,
    "scoreteam2"?: integer,
    "gamestate"?: integer
}
```

Those fields are optional. It's possible to update only one of them.

### response

400 -> errors
```json
{
    "[field]": string
}
```

### example error body

```json
{
    "message": "bad request"
}
```

---

## `DELETE /games/:id`

Delete a game. Need an authenticated admin user.

### response
200 -> success
### example success body :
```json
{
    "message": "game <id> deleted"
}
```

400 -> error

```json
{
    "[field]": string
}
```
### example error body :
```json
{
    "message": "game <id> does not exist"
}
```




## `GET /games`
Return all the current user's games. The user needs to be authenticated.
### response
200 -> success
### example success body :
```json
{
"games": [{
    "gameid": integer,
    "player1": user,
    "player2": user,
    "player3": user,
    "player4": user,
    "scorelimit": integer,
    "scoreteam1": integer,
    "scoreteam2": integer,
    "gamestate": integer,
    "created_at": string,
    "updated_at": string
    },
    {
    ...
    }]
}
```

400 -> error

This request should never return a 400 code ! The "worst" case would be an empty array of game when the user did not play any game.





