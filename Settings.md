### Appearance

#### Number of columns (default: *2*)

Number of columns used to display albums / artists, etc… No effect if `Browse by directories` is on.

### Behaviour

#### Use pretty_mpd_db (default: *on*)

`pretty_mpd_db.py` is a python script which generates a JSON file containing all the albums (name and path) of your mpd library. It allows loading covers faster because all the albums paths will be known. Otherwise to have an album path, the app needs to query the songs of the album to get the path, this is due to the design of the mpd api.

Usage :

`pretty_mpd_db.py -d mpd_music_directory_in_your_mpd_conf`

#### Browse by directories (default: *off*)

Instead of using albums, artists, etc… Directly navigate the mpd directory. For people who don't tag their files.

#### Shake to play random album (default: *off*)

Replace the current queue and play a random album.
No effect if `Browse by directories` is enabled.

### Search

#### Contextual search (default : *off*)

Search only within the collection currently displayed. Ex: If albums are displayed, only albums in this current list will be searched.

#### Fuzzy search (default : *off*)

As the name implies, it searches approximately.