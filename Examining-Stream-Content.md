# Examining Stream Content

There are many approaches to displaying what a streaming server sends back when we send it a request. One common way is to use a utility called "**curl**". 

curl is a command line program. These days it is built-into both Linux and Windows systems. Check by opening a terminal and typing `curl -h`.

## Icecast/Shoutcast Streams

Using curl, it is easy to spot the difference between an Icecast (or Limecast) server and a Shoutcast server. The response to a direct URL begins differently,

* Icecast/Limecast response begins with the line `HTTP/1.0 200 OK`, (just like a web server)
* Shoutcast response begins with the line `ICY 200 OK`.

## Example 1: A Playlist, then a Stream

We start by fetching the playlist for WGBH. This is a standard web server HTTP GET operation, nothing to do with audio streaming. 

`curl -i http://audio.wgbh.org/otherWaysToListen/WGBH.m3u > wgbhplist`

That command will place the output from their server into the file named “wgbhplist”. Header lines are included. The result looks like this in a text editor. 

```
HTTP/1.1 200 OK
Content-Length: 40
Content-Type: audio/x-mpegurl
Date: Wed, 01 Mar 2023 22:58:26 GMT
Server: Icecast 2.4.0-kh10
Cache-Control: no-cache, no-store
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Origin, Accept, X-Requested-With, Content-Type
Access-Control-Allow-Methods: GET, OPTIONS, HEAD
Connection: Keep-Alive
Expires: Mon, 26 Jul 1997 05:00:00 GMT

#EXTM3U
http://audio.wgbh.org:8000/wgbh
```

The result stored in file wgbhstream is typical of the response from an Icecast server. It begins with something that mimics HTTP headers, then the “icy-” headers to describe the stream. The only stream URL is the final line `http://audio.wgbh.org:8000/wgbh`

We can now run curl again for the direct URL to see what comes back.

`curl -i --limit-rate 500 --max-time 2 http://audio.wgbh.org:8000 > wgbhstream`

```
HTTP/1.0 200 OK
Content-Type: audio/mpeg
icy-br:96
ice-audio-info: channels=2;samplerate=44100;bitrate=96
icy-description:WGBH 89.7
icy-genre:Misc
icy-name:/wgbh
icy-pub:1
icy-url:http://www.wgbhNews.org
Server: Icecast 2.3.3-kh6
Cache-Control: no-cache
Pragma: no-cache
Expires: Mon, 26 Jul 1997 05:00:00 GMT

ï¿½ï¿½p`^@^@^BD^ï¿½(ï¿½^\ï¿½& ^Gï¿½^D#^@^Eï¿½^E^Kï¿½^L@^@ï¿½^@`ï¿½`ï¿½^@^Aw^@ï¿½}ï¿½^@^@ï¿½ esï¿½ï¿½Gï¿½^W?ï¿½/ï¿½ï¿½ï¿½^?ï¿½ï¿½ï¿½ï^@^D^SjGb ^A^E^Gï¿½L0ï¿½Ñï¿½Õ±é±­}:Qï¿½Û±ï¿½ï¿½^?^Úµ¿½Üï¿½ï¿½%^Cwa^\ï¿½^@$
7ï¿½ï¿½×¦Wï¿½^Rï¿½ï¿½ï¿½Õ¦Ò¦(9N^Z^B,Ç¦5×¦Ú@sf^Fï¿½WÍ¦ï¿½9ï¿½Kï¿½Ã¦5^P^?Ñ¦Õ¦ï¿½ï¿½r`%ï¿½^Aï¿½^BBhf^P^@)ï¿½^Xï¿½^HB^@^Få¦­ï¿½^G!^DWï¿½ï¿½$F^E^Vï¿½~mlhï¿½%ï¿½^K)Éï¿½ï¿½ Ê¬-ï¿½^ï¿½Û¬ï¿½ï¿½"ï¿½]tï¿½Yï¿½ï¿½ï¿½Ý¬ï¿½ï¿½uLï¿½^F^XÅ¬GGï¿½?ï¿½ï¿½Ó¬ kï¿½-ï¬­ï¿½wï¿½ï¬­cÝ¬Pï¿½~YCï¿½ï¿½tï¿½SCï¿½A=uï¿½ï¿½[ï¿½Ë±ï¿½J@bAï¿½ï¿½Ù^Ã^A^K^Ke^E.c^UÓï¿½^?Ð¯ï¿½ï¿½p`Oï¿½^Q;^ADhA^P^@3Ì¯h^P^H^Bï¿½^FH^K C^D@^@ï¿½^A`ä
```

This result stored in file wgbhstream is typical of the response from an Icecast server. It begins with something that mimics HTTP headers, then the “icy-” headers to describe the stream.

### Example 2: Shoutcast direct URL

Look at the (direct) stream URL for Adore Vocal Jazz (http://sc-ajazz.1.fm:5084).

The curl parameters prior to the URL limit the output to something manageable.

`curl -i \--limit-rate 500 \--max-time 2 http://sc-ajazz.1.fm:5084 > adorestream`

That command will place the output from their server into the file named "adorestream". The result looks like this,

```
ICY 200 OK
icy-notice1:<BR>This stream requires <a href="http://www.winamp.com/">Winamp</a><BR>
icy-notice2:SHOUTcast Distributed Network Audio Server/Linux v1.9.8<BR>
icy-name:1.FM - ADORE JAZZ RADIO
icy-genre:Vocal Jazz Standards
icy-url:http://www.1.fm
content-type:audio/aacp
icy-pub:1
icy-br:64

ï¿½ï¿½\ï¿½-aï¿½!^[U=ï¿½
ï¿½a^HÐ¬7^L^Eï¿½ï¿½`ï¿½Âµ7jï¿½Tï¿½^E^H3E.ï¿½^A^[^Aï¿½ï¿½h^Eï¿½Mï¿½ï¿½|^@^K1^_^Oï¿½ï¿½ï¿½ï¿½*qJ:ï¿½82ï¿½^YRï¿½ï¿½ï¿½Ùµï¿½1ï¿½ï¿½^[u ^ï¿½dï¿½^Zï¿½^]PÙµ-Ïµ. |hï¿½Lï¿½Øµ1ï¿½ï¿½ï¿½^UQï¿½'^Fï¿½ï¿½Eï¿½^Y-nï¿½Nï¿½Nï¿½ï¿½ï¿½ï¿½^@ï¿½$
^P^@$^Fccï¿½^Z=ï¿½ï¿½ï¿½?N9Wï¿½Î
+ï¿½ï¿½-^Tï¿½ï¿½'Iï¿½1^Kï¿½7ï¿½h^Xï¿½UQ-Tï¿½ï¿½ï¿½^^X^Bï¿½ï¿½^?ï¿½F1|^NB/^X~ï¿½ï¿½\ï¿½.Aï¿½!^[UEï¿½ï¿½FV@Xï¿½%Jï¿½3ï¿½ï¿½ï¿½ï¿½h^C|^GQï¿½ï¿½!^G^W^HXï¿½U$ï¿½ï¿½^ÃGï¿½^@
^\ï¿½1ï¿½ï¿½#I^Nï¿½ï¿½^@>ï¿½ï¿½ï¿½ï¿½Í
```

The stream begins with “headers” that describe the station and the stream. We see that the stream is provided by a Shoutcast server, using an aacp codec, at a rate of 64kbps. Then there is a blank line followed by the stream of audio data.

## HLS/DASH streams

The playlist formats have been provided in Wiki page "Discovering Stream URLS". The curl commands to retrieve them are similar to those above.
