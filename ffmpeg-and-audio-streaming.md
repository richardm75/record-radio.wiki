## ffmpeg and audio streaming

The Rec-Radio scripts use ffmpeg. Versions of ffmpeg are compiled for Linux, Mac and Windows.

ffmpeg will happily consume an m3u8 playlist and start downloading/recording an audio stream. But ffmpeg does not accept m3u/pls style playlists. Probably this is because the syntax is not well defined and therefore not easily predictable. This means that for Icecast/Shoutcast stations, we must provide a direct URL rather than a playlist. The only option is to manually download the m3u/pls playlist, look inside it with a text editor, and extract the direct URL. Usually we find a URL that points to such a playlist via a web browser. In that case, right-click on the link and select "save-as". Then open the playlist in any text editor. There will be one or more direct URLs included. Choose any one and try it out in a player.
