## Get

### GET /api/players

returns all players, TODO: filters like `?order_by=name|rank|id|`, `?sort=asc|desc`

return ex:
```json
[
{
"id":1,
"name":"aname",
"rank":1000
}, 
..
]
```

<br/>

### GET /api/players/:query

returns the player with the given name or id :query.

request ex: ```/api/players/yujas```

return ex: 
```json
{
"id":27,
"name":"yujas",
"rank":2375
}
```

<br/>

### GET /api/search/:query

returns a list of players who's names are similar to the input name

request ex: ```/api/players/yuj```

return ex: 
```json
[
{
"id":27,
"name":"yujas",
"rank":2375
}
]
```

<br/>

### GET /api/matches
returns all matches. TODO: filters like `?before=`, `?after=`, `?has_player=<query>`

return ex:
```json
[
{
"id":1,
"player_a":1,
"player_b":2,
"a_score":5,
"b_score":6,
"a_delta":2,
"b_delta":-2,
"epoch":1658084340936
},
.. 
]
```

<br/>

### GET /api/matches/:id
returns the match with the given id.
return ex: 
```json
{
"id":1,
"player_a":1,
"player_b":2,
"a_score":5,
"b_score":6,
"a_delta":2,
"b_delta":-2,
"epoch":1658084340936
}
```

<br/>

## Post

### POST /api/players/add
adds a player to the database.

request ex:
```json
{
"token":"test",
"name":"someonenew",
"elo":"1250" // Default elo being 1250 for neophyte
}
```

<br/>

### POST /api/matches/add
adds a match to the database.

request ex: 
```json
{
"token":"test",
"player_a":"player_a_name",
"player_b":"player_b_name",
"score_a":5,
"score_b":6,
"ping_a":0,
"ping_b":10
}
```
(Returns a match, like /api/matches/x)

<br/>

### POST /api/matches/dummy
calculates a mock match to see results

Note that no token is needed here.

request ex: 
```json
{
"player_a":"player_a_name",
"player_b":"player_b_name",
"score_a":5,
"score_b":6,
"ping_a":0,
"ping_b":10
}
```

Returns a match, along with debug info.

return ex:
```json
{
"id":1,
"player_a":1,
"player_b":2,
"a_score":1,
"b_score":1,
"a_delta":0,
"b_delta":0,
"debuginfo": {
    "time": 24, //μs
    "ability_a": 1625,
    "ability_b": 1625,
    "expected_a": 0.5, //expected score a
    "expected_b": 0.5, //expected score b
    "actual_a": 0.5, //actual score a
    "actual_b": 0.5 //actual score b
},
"epoch":1658084340936
}
```

<br/>

## Notes

* Successfully getting rows will yield a 200 OK Code
* Unsuccessfully getting rows will yield a 400 BAD REQUEST Code (Usually with a `No {player || match} was found` return (`api/players/*`) or a `{playername} not a valid player` return (`api/matches/add`))
* Adding a player or match will always yield a 201 CREATED Code
* Adding a player or match will not succeed if the same entry already exists (as adding an entry is useless / would result in an sql error)