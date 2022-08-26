### GET /api/players

/api/players currently allows 2 url parameters for filtering:

* ?max=x
* ?min=x

?max sets the maximum rank a player can have

?min sets the minimum rank a player can have

these two can be used for quickly filtering players of similar skill level or rank.

ex. to only get players with a neophyte rank, use /api/players?min=1000&max=1500

<br/>

### GET /api/matches

/api/matches currently allows 3 url params for filtering (none of which I've tested lol I have no matches on local db)

* ?has_player
* ?before
* ?after

?has_player only gives matches that have a certain player (takes name or id) as player_a or player_b


?before only gives matches that happened before a certain epoch

?after only gives matches after a certain epoch

<br/>