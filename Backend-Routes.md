# Backend Routes

## HTML
* ```GET /``` ```StaticPagesController#root```

## API Endpoints
### ```users```
* ```GET /api/users``` - returns the user information of the displayed songs, and for the User Search feature
* ```POST /api/users``` - sign up

### ```session```
* ```POST /api/session``` - login
* ```DELETE /api/session``` - logout

### ```songs```
* ```GET /api/songs``` - returns relevant songs (filtered by ```data```/```params```)
* ```GET /api/songs/:id``` - returns a song
* ```POST /api/songs``` - creates a song
* ```PATCH /api/songs``` - edit a song
* ```DELETE /api/songs``` - delete a song

### ```comments```
* ```POST /api/songs/:song_id/likes``` - adds a comment to a song
* ```DELETE /api/songs/:song_id/likes``` - a user can delete their comment from a song

### ```follows```
* ```POST /api/users/:user_id/follows``` - follows a user
* ```DELETE /api/users/:user_id/follows``` - unfollows a user



_Note: likes does not include a_ ```GET``` _route because we will have these routes render the_ ```api/chirps/show.json.jbuilder``` _view. See [Sample State](https://github.com/codedbyq/CloudSound/wiki/Sample-State)._