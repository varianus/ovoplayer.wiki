## *NOTE: This in only a draft. Network protocol is still under development.*

### Introduction

Ovoplayer support remote control over a TCP/IP connection, with notifications of player events.

The communication is bidirectional

The network protocol is made of structured messages.

<h4 id="size">Message length</h4>
Each message is prefixed by its length, excluding the length field itself. The length could be expressed in bytes (default) or UTF8 chars as needed, for example, by Android.

Messages sent to server must always contain length expressed in bytes. Length of messages sent from server depends on value passed to **CATEGORY_CONFIG:COMMAND_SIZEMODE** command.

To avoid sending binary data, length is defined as a 24-bit unsigned integer. This 3-byte integer is then encoded in Base64, so it became a 4 byte ASCII string.

For example you have to send a message which length is **6867**.<br/> 
This number can be represented as 24-bit integer in network order. In hex this is represented as **$00 $1A $D3**.<br/>
This three bytes are then encoded using the Base64 MIME algorithm.<br/>
The output is a string containing the four ASCII characters **"ABrT"**. So the message will be prefixed by this string.

When the peer receive the message, it will read the first four chars. The process is reversed, so the application knows how many chars it must read to get the full message.

The maximum message size is 16 Mb ( 2<sup>24</sup> bit = 16,777,216 bytes).

#### Message structure

Messages are text based and UTF-8 encoded.


    <size><category>:<command>[=params]

where:

- "size" - 4 byte ASCII string. It contains the length of the message, see ["Message length"](#size) for definitions
 
- "category" - a variable length string, delimited by a colon. 

- "command" - a variable length string. If command contain parameter, it is delimited by a equal sign. 

- "params" - a variable length string, representing a text o a number


## Defined messages

### CATEGORY_CONFIG = 'cfg'

This category contains commands to configure current connection. 

Command<br>value|Description|Parameter
-------|-----------|-------
**COMMAND_SIZEMODE**<br>'size'| Choose how to count message length|*number:*<br/>  0 = Message length is expressed in byte (default) <br/>1 = Message length is expressed in UTF8 chars (Android mode)

<br/>

### CATEGORY_ACTION = 'act'

This category contains basic playback controls. 
This messages are sent from the client to the player

Command<br>value|Description|Parameter
-------|-----------|-------
**COMMAND_PLAY**<br>'play'| Start playing current song or resume pause playback.|*optional number:*<br/>index of song to play in current playlist
**COMMAND_STOP**<br>'stop'| Stop playing|none
**COMMAND_PAUSE**<br/>'pause' | Pause current song playback|none
**COMMAND_PLAYPAUSE**<br/>'playpause' | Switch between playing and paused state|none
**COMMAND_NEXT**<br/>'next' | Skip to next song in playlist|none
**COMMAND_PREVIOUS**<br/>'previous' | Skip to previous song in playlist|none
**COMMAND_SEEK_P**<br/>'seek+' | Skip 10 seconds forward in current song|none
**COMMAND_SEEK_M**<br/>'seek-' | Skip 10 seconds backward in current song|none
**COMMAND_SEEK**<br/>'seek' | Skip to a new position in current song.|*number:*<br/> New position in seconds
**COMMAND_SETVOL**<br/>'vol' | Set current playback volume.|*number:*<br/> New volume in the range 1..256.
**COMMAND_MUTE**<br/>'mute' | Mute player while continuing playback|none
**COMMAND_UNMUTE**<br/>'unmute' | Unmute player|none
**COMMAND_LOOP**<br/>'loop' | change repeat mode|*number:*<br/>0 = None<br/> 1 = Repeat track<br/>2 = Repeat album<br/>3 = Repeat playList
<br/>

### CATEGORY_FILE = 'fil'

This category contains command for adding songs to current playlist. 
This messages are sent from the client to the player.

All commands in this category requires a filename in the parameter field.

Command<br>value|Description|Parameter
-------|-----------|-------
**COMMAND_ENQUEUE**<br/>'e'| Add the song at the end of current playlist.|*String:* <br/>File name
**COMMAND_CLEAR_AND_PLAY**<br/>p'|Clear current playlist, add the song and start playing.|*String:*<br/> File name
**COMMAND_ENQUEUE_AND_PLAY**<br/>'x'|Add the song at the end of current playlist and begin playing it.|*String:*<br/> File name

<br/>

###   CATEGORY_APP = 'app';  
This category contains commands to control player.
This messages are sent from the client to the player.
Commands in this category do no have parameters.

Command<br>value|Description|Parameter
-------|-----------|-------
**COMMAND_ACTIVATE**<br/>'activate'|Bring player to front on desktop|none
**COMMAND_QUIT**<br/>'quit'|Exit player|none
**COMMAND_CLOSE**<br/>'close'|Close player window|none
<br/>

###   CATEGORY_REQUEST = 'req'
This category contains commands to ask player for information about itself or songs.
Usually the player will replay with the same command in the "info" category (see below).

Command<br>value|Description|Parameter
-------|-----------|-------
**INFO_ENGINE_STATE**<br/>'state' | Get  player state|none 
**INFO_POSITION**<br/>'pos' | Get current song position |none 
**INFO_VOLUME**<br/>'vol' | Get current volume|none 
**INFO_METADATA**<br/>'meta' | Get [metadata](#metadata) for a song|*optional number:*<br/>index of requested song in current playlist. If missing use current song
**INFO_PLAYLISTCOUNT**<br/>'count' | Get number of songs in current playlist|none 
**INFO_COVERURL**<br/>'coverurl' | Get a file name for current song cover image|none 
**INFO_COVERIMG**<br/>'coverimg' | Get cover of current song|*optional:*<br/>Desired size of image in pixel, format \<width\>x\<height\>
**INFO_FULLPLAYLIST**<br/>'playlist' | Get current playlist [metadata](#metadata)|none
**INFO_LOOP**<br/>'loop' | Get current repeat mode|*number:*<br/>0 = None<br/> 1 = Repeat track<br/>2 = Repeat album<br/>3 = Repeat playList
<br/>

###   CATEGORY_INFORMATION = 'inf'

Command<br>value|Description|Parameter
-------|-----------|-------
**INFO_ENGINE_STATE**<br/>'state' | Player state|*number:*<br/>  0 = Stopped / Idle <br/>1 = Playing<br/>2 = Paused <br/>
**INFO_POSITION**<br/>'pos' | Song position |*number:*<br/>Song position in milliseconds
**INFO_VOLUME**<br/>'vol' | Volume|*number:*<br/>volume in the range 1..256.
**INFO_METADATA**<br/>'meta' | [metadata](#metadata) for song|[metadata](#metadata) 
**INFO_PLAYLISTCOUNT**<br/>'count' | Songs in current playlist|*number:*<br/>Count
**INFO_COVERURL**<br/>'coverurl' | Image file name |*String:*<br/>Name of the file which contains cover for current image. If image is contained in song tags, a temporary file will be created.
**INFO_COVERIMG**<br/>'coverimg' | Get cover of current song
**INFO_FULLPLAYLIST**<br/>'playlist' | Current playlist|[playlist](#playlist)
**INFO_LOOP**<br/>'loop' | Current repeat mode|*number:*<br/>0 = None<br/> 1 = Repeat track<br/>2 = Repeat album<br/>3 = Repeat playList
<br/>

<h4 id="metadata">Metadata</h4>
Metadata structure contains the audio tags extracted from the track file. 

Metadata are text based and UTF-8 encoded with this structure:

    <totalsize><fieldsize>fieldvalue<fieldsize>fieldvalue<fieldsize>fieldvalue ...

where:

- "totalsize" - 4 byte ASCII string. It contains the total length of the structure, see ["Message length"](#size) for definitions
- "fieldsize" - 4 byte ASCII string. It contains the length of the field value 
- fieldvalue  - A variable length string containing field value. May be missing if "fieldsize" is equal to AAAA, which means 0 in this protocol.

Metadata contains all the following field in this exact order:

Field|Description
-------|-----------
index | Index in current playlist of this track
id |  ID of this track on medialibrary DB 
FileName | Absolute name of this file on server file system)
Album | Album containing this track
AlbumArtist | Album Artist
Artist | Artist 
Comment | comment included in this track
Duration | duration in milliseconds
Genre | Genre string
Title | 
TrackString | track number in album
Year |


<h4 id="playlist">Playlist</h4>

-	Count
- 	Array of metadata