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
  "filename":"/jpop/ALTIMA%20-%20Burst%20the%20Gravity.mp3",
  "md5":"36eff6c6d62efb387051e25e61b1d4dc",
  "bitrate":"192017.23054833",
  "size":"6440847",
  "bitrate_mode":"vbr",
  "album":"ALTIMA - Burst the Gravity - Single",
  "album_artist":"ALTIMA",
  "artist":"ALTIMA",
  "genre":"JPop",
  "title":"Burst the Gravity",
  "length":"4:27",
  "status":"200",
  "message":"request successful"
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
{
  "status":"200", 
  "message": "[
    {
      "filename":"\/nightcore\/Getter%20Jaani%20-%20Rockefeller%20Street%20%28Nightcore%29.mp3",
      "md5":"534baf901f4b07585ebe57beac550f40",
      "bitrate":"192000",
      "size":"3518592",
      "bitrate_mode":"cbr",
      "album":"","album_artist":"Getter Jaani",
      "artist":"Getter Jaani",
      "genre":"nightcore",
      "title":"Rockefeller Street (Nightcore)",
      "length":"2:27",
      "status":"200",
      "message":"request successful"
    },
    ...
  ]"
}
````