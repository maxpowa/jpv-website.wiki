## http://test.everythingisawesome.us/api/v1/

###Overview

This API provides simple access to data relating to audio files found on the site, including titles, artist names, and album art, as well as useful metadata such as bitrate or length.

###Terms of Use

Don't be a jerk. Try to avoid abusing the API, as access to it can be restricted if it gets abused.

## Album art

### /art/

##### Overview
Retrieve album art (shrunk to max-width/height of 70px)

###### URL
    /art/<genre>/<file>
###### Parameters
- `<genre>` - Genre which the file is located under **(required)**.
- `<file>` - File in question **(required)**.

###### Example
    GET /art/jpop/ALTIMA%20-%20Burst%20the%20Gravity.mp3
###### Response
![Album Art Image](http://test.everythingisawesome.us/api/v1/art/jpop/ALTIMA%20-%20Burst%20the%20Gravity.mp3)

## Song Data

### /song/

##### Overview
Retrieve JSON metadata from song's id3 tags

###### URL
    /song/<genre>/<file>
###### Parameters
- `<genre>` - Genre which the file is located under **(required)**.
- `<file>` - File in question **(required)**.

###### Example
    GET /song/jpop/ALTIMA%20-%20Burst%20the%20Gravity.mp3
###### Response
````
{
  "hash": "bfab61950ab474118e5fd7e5073a9a27",
  "filename": "jpop\/4to6 - Watashi no tokei wa gyaku kaiten!.mp3",
  "bitrate": "320000",
  "size": "12139738",
  "bitrate_mode": "cbr",
  "album": "Watashi no tokei wa gyaku kaiten!",
  "album_artist": "4to6",
  "artist": "4to6",
  "genre": "JPop",
  "genre_folder": "jpop",
  "title": "Watashi no tokei wa gyaku kaiten!",
  "length": "4:59",
  "href": "jpop\/4to6%20-%20Watashi%20no%20tokei%20wa%20gyaku%20kaiten%21.mp3"
}
````

## Song List (genre based)

### /list/

##### Overview
Retrieve a list of songs that match the given genre

###### URL
    /list/<genre>
###### Parameters
- `<genre>` - Genre to get songs from **(required)**.

###### Example
    GET /list/nightcore
###### Response
````
[
  {
    "hash": "bfab61950ab474118e5fd7e5073a9a27",
    "filename": "\/jpop\/4to6 - Watashi no tokei wa gyaku kaiten!.mp3",
    "bitrate": "320000",
    "size": "12139738",
    "bitrate_mode": "cbr",
    "album": "Watashi no tokei wa gyaku kaiten!",
    "album_artist": "4to6",
    "artist": "4to6",
    "genre": "JPop",
    "genre_folder": "jpop",
    "title": "Watashi no tokei wa gyaku kaiten!",
    "length": "4:59",
    "href": "jpop\/4to6%20-%20Watashi%20no%20tokei%20wa%20gyaku%20kaiten%21.mp3"
  },
  ...
]
````

## Search

### /search/

##### Overview
Retrieve a list of songs that match the given genre

###### URL
    /search/<query>
###### Parameters
- `<query>` - Search query **(required)**.

###### Example
    GET /search/magic%20hour
###### Response
````
[
  {
    "hash": "c7b57e800dca596d76bf2a57614b8d59",
    "filename": "\/jpop\/AKINO ft. bless4 - EXTRA MAGIC HOUR.mp3",
    "bitrate": "320000",
    "size": "10257609",
    "bitrate_mode": "cbr",
    "album": "EXTRA MAGIC HOUR (Single)",
    "album_artist": "AKINO ft. bless4",
    "artist": "AKINO ft. bless4",
    "genre": "JPop",
    "genre_folder": "jpop",
    "title": "EXTRA MAGIC HOUR",
    "length": "4:15",
    "href": "jpop\/AKINO%20ft.%20bless4%20-%20EXTRA%20MAGIC%20HOUR.mp3"
  }
]
````