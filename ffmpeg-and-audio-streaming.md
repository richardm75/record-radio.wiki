## ffmpeg and audio streaming

The Rec-Radio scripts use ffmpeg. Versions of ffmpeg are compiled for Linux, Mac and Windows.

A single line ffmpeg command in the scripts does all the hard work.

* ffmpeg understands transmission protocols for Icecast/Shoutcast and HLS/DASH.
* ffmpeg discovers the codec used in transmission.
* ffmpeg discovers the bandwidth of the transmission.
* ffmpeg receives audio packets and stores them in a file.
* At the end of the recording, ffmpeg adds metadata to the recorded file.

ffmpeg will happily consume an m3u8 playlist and start downloading/recording an audio stream. But ffmpeg does not accept m3u/pls style playlists. Probably this is because the syntax is not well defined and therefore not easily predictable. This means that for Icecast/Shoutcast stations, we must provide a direct URL rather than a playlist. The only option is to manually download the m3u/pls playlist, look inside it with a text editor, and extract the direct URL. Sometimes we find a URL that points to such a playlist via a web station we page. In that case, right-click on the link and select "save-as". Sometimes it is necessary to use another way such as a TuneIn search, or browser developer tools. In either case, open the playlist in any text editor. There will be one or more direct URLs included. Choose any one and try it out in a player.
