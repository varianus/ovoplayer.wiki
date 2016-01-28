----------------

*Changes in 1.3.0 RC1*

New Features:

- **Automatic Playlist**. Create a playlist with extensive filtering/search capabilities
- Export playlist in m3u or m3u8
- Add support for GStreamer 1.0, if installed
- Add play/enqueue action to file system browser
- Retrieve version info from audio engines

Refactor:

- Better Unicode support
- Better libMPV support
- Refactor remote control protocol. Needed for upcoming network remote
- Better detection and initialization of audio engines
- Redesigned menus
- Simplified preferences screen

plus a lot of bugfixes. 

*Changes in 1.2.1 release*

- Fix some bugs and memory leaks
- Reenable tag caching: dramatically improve performance of user interface and reduce disk activity

*Changes in 1.2.0 release*

- Added support for [libMPV](http://mpv.io) audio engine
- Better support for Unicode in filename and tags
- Support MP4 tags, only reading

