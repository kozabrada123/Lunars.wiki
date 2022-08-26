### GET /api/players

/api/players currently allows 2 url parameters for filtering:

* ?max=x - sets the maximum rank a player can have
* ?min=x - sets the minimum rank a player can have


these two can be used for quickly filtering players of similar skill level or rank.

ex. to only get players with a neophyte rank, use /api/players?min=1000&max=1500

<br/>

### GET /api/matches

/api/matches currently allows 3 url params for filtering (none of which I've tested lol I have no matches on local db)

* ?has_player - only gives matches with a specific player
* ?before - only gives matches before a certain epoch
* ?after - only gives matches after a certain epoch


<br/>

### Universal

These url parameters apply to all GET requests:

* ?limit - sets a limit of entries
* ?offset - sets an offset for the query
* ?sort - sorts by columns. Usage: , divides sorts, a | divides the column and the sort type. ex: ?sort=column,column|type 
