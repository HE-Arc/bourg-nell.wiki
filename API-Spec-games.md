## `api/games`

### `POST api/games`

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

## `api/games/by-user/:userId`

### `GET api/games/by-user/:userId?[limit=int];[start=int]`

Get games played by user

#### Query parameters

##### limit: int

Number of games to get from the server

default = 20

#### start: int

Describe offset in query

example : limit=20;start=20

Will get the get games [20,21,22,23,...,39,40]

default = 0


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

## `api/games/:id`

### `GET api/games/:id`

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

### `PATCH api/games/:id`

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

### `DELETE api/games/:id`

Delete a game

#### response

204 -> success

401 -> not connected

403 -> not game server


### `GET api/games`

Return all games




