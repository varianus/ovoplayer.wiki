#### Introduction 

[OvoPlayer](home) need a third-party multimedia engine in order to play media files. Usually one or more of this engines are already installed on your computer, so there are very high chances that Ovoplayer runs "out-of-the box".

[OvoPlayer](home) will automatically search for any supported engines on first run and, if you have more than one engine installed, will try to choose the best one. 

You can change this setting at any time.
Changing audio engine currently require a restart of the player.

This is the list of the currently supported engines. Follow the link for more information, download links and install instructions.

Engine|Windows|Linux|Notes
------|------|---|----
 [VLC](VLC)|✔|✔| Preferred choice
 [MPlayer](MPlayer)|✔|✔|play almost any format, tested on Linux and Windows
 [XINE](XINE)|U|✔|almost complete (some performance issues), tested on Linux
 [BASS](BASS)|✔|✔|complete, tested on Windows
 [GStreamer](GStreamer)|✔|U|complete, tested on Linux  
 [DirectShow](DirectShow)|✔|N|complete, Windows only (may need codec installation)
 [MediaFoundation](MediaFoundation)|✔|N|complete, Windows only (may need codec installation)
 [MPV](MPV)|✔|✔|**Experimental support**
 [FFMPEG](FFMPEG)|✔|✔|**Dropped support**

- [U] : Untested, it may be working
- [N] : Not available on this platform