## API

Watcher supplied a simple api for submitting and retrieving information.

The api can be accessed at:

`http://host:port/api`

#### apikey
`/api?apikey=abcdef123456789`

All api requests must include your api key.

## MODE
`/api?mode=liststatus`

All api requests must include a mode.

#### liststatus
`/api?mode=liststatus`

Returns a list of movies in the user's Status page. Includes movie status, quality settings, and media information such as rating, plot, and imdb id.

#### addmovie
`/api?mode=addmovie&imdbid=tt1234567`

Adds movie to the user's wanted list. Adds with default quality options as defined in Settings/Quality. Returns success or failure message.

#### removemovie
`/api?mode=removemovie&imdbid=tt1234567`

Removes movie from the user's wanted list. Returns success or failure message.
