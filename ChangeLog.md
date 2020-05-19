----------------
## *Changes in 1.4.0 Development branch*

### New Features:
- Full hi-dpi support 
- Equalizer on supported engine
- Show cover preview when hovering icon on windows taskbar
- Show media info for all song in an album
- Optionally pause player when screen is locked (Windows only)
- Show media info for all song in an album
- Show list of added or updated files after collection update

### Refactor:
- Rewrite of OpenLib engine
- Render icons using an embedded font 
- Many fixes on audio engines and user interface
- Network remote control in now  based on websocket, so player can be controlled by web browser, see [ovoplayer-webremote](https://github.com/varianus/ovoplayer-webremote)

New Features:
## *Changes in 1.3.0*

### New Features:

- **Automatic Playlist**. Create a playlist with extensive filtering/search capabilities
- Export playlist in m3u or m3u8
- Add support for GStreamer 1.0, if installed
- Add play/enqueue action to file system browser
- Retrieve version info from audio engines

### Refactor:

- Better Unicode support
- Better libMPV support
- Refactor remote control protocol. Needed for upcoming network remote
- Better detection and initialization of audio engines
- Redesigned menus
- Simplified preferences screen

plus a lot of bugfixes. 

## *Changes in 1.2.1 release*

- Fix some bugs and memory leaks
- Reenable tag caching: dramatically improve performance of user interface and reduce disk activity

## *Changes in 1.2.0 release*

- Added support for [libMPV](http://mpv.io) audio engine
- Better support for Unicode in filename and tags
- Support MP4 tags, only reading

