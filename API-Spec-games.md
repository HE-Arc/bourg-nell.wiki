## `api/games`

### `POST /games`

Create a game,
Can only be called by the game server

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

401 -> not connected

403 -> not gameserver

400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "player1": "player1 doesn't exists"
}
```

## `/games/by-user/:userId`

Get games played by user

#### response

200 -> success

```
{
    gameId: string,
    player1: string,
    player2: string,
    player3: string,
    player4: string,
    scoreLimit: number,
    scoreTeam1: number,
    scoreTeam2: number,
    gameState: number,
    creationDate: number
}[]
```

401 -> not connected

403 -> not gameserver

400 -> errors
```
{
    [field]: string
}
```

#### example error body

```json
{
    "player1": "player1 doesn't exists"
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
    player1: string,
    player2: string,
    player3: string,
    player4: string,
    scoreLimit: number,
    scoreTeam1: number,
    scoreTeam2: number,
    gameState: number,
    creationDate: number
}
```

404 -> Game doesn't exist


<hr/>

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




