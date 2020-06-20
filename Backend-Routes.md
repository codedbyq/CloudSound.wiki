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
* ```POST /api/songs/:song_id/comment``` - adds a comment to a song
* ```DELETE /api/songs/:song_id/comment``` - a user can delete their comment from a song

### ```follows```
* ```POST /api/follows``` - follows a user
* ```DELETE /api/follows``` - unfollows a user




_Note: ```comments``` does not include a_ ```GET``` _route because we will have these routes render the_ ```api/songs/show.json.jbuilder``` _view. See [Sample State](https://github.com/codedbyq/CloudSound/wiki/Sample-State)._