# `/nowplaying [imagegen] [user] [uselastfm] [discord_user]`
`/nowplaying` gets your currently playing music using musicbrainz or lastfm. 
`[imagegen]` generates a pretty image using the info, and is defaulted to false.

# `/nowplayingartist [user] [uselastfm] [discord_user]`
`/nowplayingartist` gets the artist of the currently playing song

# `/musicinfo <url|string>`
musicinfo searches your song using song.link. if the provided string is a valid url, it will directly use song.link, otherwise it will search it using deezer api then pipe that through song.link

# `/grid [period] [user] [uselastfm] [discord_user]`
grid gets a cover art grid from the stats of a given user. 
`period` defaults to 1 week.


**WARN: if you havent provided your lastfm/musicbrainz info using `/config nowplaying`, and the arguments `user` and `uselastfm` are empty, the bot will nag at you. you have to either use `/config nowplaying` to save it, or use those two arguments to use it temporarily**