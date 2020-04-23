### `users`
* `POST /api/users` - sign up

### `my_lists`
* `GET /api/my_list` - shows the user's list         
* `POST /api/my_list` - create a list
* `EDIT /api/my_list/:id` - edit the list
* `UPDATE /api/my_list/:id` - update the list
* `POST /api/my_list/:movie_id` - add the specified movie to list
* `POST /api/my_list/:tv_show_id` - add the specified TV Show to list
* `DELETE /api/my_list/:movie_id` - delete specified movie from list
* `DELETE /api/my_list/:tv_show_id` - delete specified TV Show from list

### `genres`
* `GET /api/genre/:id` - get list of movies or TV Shows by genre

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out  

### `tv_shows`
* `GET /api/tv_show` - shows all lists by genre
* `GET /api/tv_show/:genre_id` - get specific list   
* `GET /api/tv_show/:actor_id` - show list of TV Shows linked to actor
   
### `episodes`
* `GET /api/episodes/:season_id` - show all episodes for season
* `GET /api/episode/:id` - show specific episode

### `seasons`
* `GET /api/seasons/:tv_show_id` - show all seasons for show
* `GET /api/seasons/:id` - show specific season

### `movies` 
* `GET /api/movies/:genre_Id` - get all movies by genre
* `GET /api/movies/:id` - get specific movie
* `GET /api/movies/:actor_id` - show list of movies linked to actor 

