## `/games`

### `POST /games`

Create a game,
Can only be called by an admin user

#### request body

```
{
    player1: string,
    player2: string,
    player3: string,
    player4: string,
    scoreLimit: number
}
```

#### response

200 -> success

```
{
    gameId: string
}
```

400 -> error append
```
{
    error : string
}
```

#### example error body

```json
{
    "error": "missing parameter(s)"
}
```

## `/games/by-user/:userId`

Get games played by user

#### response

200 -> success

```
{
games: [{
    gameId: string,
    player1: user,
    player2: user,
    player3: user,
    player4: user,
    scoreLimit: number,
    scoreTeam1: number,
    scoreTeam2: number,
    gameState: number,
    creationDate: number
    },
    {
    ...
    }]
}
```
400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "message": "user <userId> does not exist"
}
```

## `/games/:id`

### `GET /games/:id`

Get game infos

#### response

200 -> success

```
{
    gameId: string,
    player1: user,
    player2: user,
    player3: user,
    player4: user,
    scoreLimit: number,
    scoreTeam1: number,
    scoreTeam2: number,
    gameState: number,
    creationDate: number
}
```

400 -> Game doesn't exist

#### example error body

```json
{
    "message": "user <userId> does not exist"
}
```

---

### `PATCH /games/:id`

Patch game informations

#### request body

```
{
    scoreTeam1?: number,
    scoreTeam2?: number,
    gameState?: number
}
```

#### response

204 -> success

401 -> not connected

403 -> not game server

400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "gameState": "gameState 42 isn't a valid game state"
}
```

<hr/>

### `DELETE /games/:id`

Delete a game

#### response

204 -> success

401 -> not connected

403 -> not game server


### `GET /games`

Return all games




