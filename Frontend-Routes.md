## Frontend Routes

The components are organized as follows:
* ```Root```
     * ```App```
          * ```NavBar```
          * (main component will go here)
          * ```Footer```

The following routes, defined in ```App```, will render components between the ```NavBar``` and ```Footer```.

* ```/login```
     * ```SessionForm```
* ```/signup```
     * ```SessionForm```
* ```/discover```
     * ```SongIndex```
          * ```SongIndexItem```
* ```/users/:userId```
     * ```ProfileComponent```
     * ```SongIndex```
          * ```SongIndexItem```
* ```/songs/new```
     * ```SongForm```
* ```/songs/:songId```
     * ```SongShow```
          * ```SongDetails```
          * ```Comments```
* ```/songs/:songId/edit```
     * ```SongForm```