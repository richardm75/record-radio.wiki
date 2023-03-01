## Stream Players

There are many players that can play a URL, either a playlist or a direct URL. For example,

- VLC, available on all platforms.
- Foobar200 for Windows.
- mpv, mplayer, etc on Linux

It is interesting when the player will also display information about the stream.

- Bit Rate
- Content-Type (aka Codec), either audio/mp3 or audio/aac(p)
- Stream Name
- Server Type (Icecast/Limecast or Shoutcast or HLS/DASH)

Quite a few players do not display the server type. For example VLC, an excellent application, available across all systems, which handles everything for audio and video, fails to show the server type of the streaming server.

If you want to examine the details, you'll can use the curl utility (see the section below titled "Examining Stream Content").

