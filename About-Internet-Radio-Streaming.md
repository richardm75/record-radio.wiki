# About Internet Radio Streaming

The key question that needs an answer for Rec-Radio is "how do you discover the correct stream URL for a station?"

If you already know about streaming methods, skip the early sections and go directly to section [Discovering stream URLs](#discovering-stream-urls)

## Streaming Servers and Types

For many years the vast majority of internet radio streams have been provided by one of two server types,

- Icecast (or Limecast) <http://icecast.org/>
- Shoutcast (Now called SHOUTcast DNAS) <http://www.shoutcast.com/BroadcastNow>

Icecast and Shoutcast servers respond to streaming requests in slightly different ways. Icecast mimics the HTTP response from a web server by sending a block of headers followed by the (audio) data. Shoutcast does not send a block of headers, only the data stream, although Shoutcast does embed similar descriptive headers in the beginning of the data stream.

More recently broadcasters have been switching to pure HTTP(s) protocols such as HLS (HTTP Live Streaming) or MPEG-DASH (Dynamic Adaptive Streaming over HTTP). One example is the BBC in London where many of their stations are only available as HLS streams.

HLS/DASH streams rely on a playlist, almost always in .m3u8 format. Stream data is split into a sequence of numbered blocks. The playlist contains a list of the next blocks to be downloaded into a player. When the player is nearing the end of it's current playlist, it requests an updated playlist from the server so that the audio will not be interrupted. All transfers, bothe playlists and blocks, are standard HTTP file fetches. Both methods allow for adaptive streaming rates, providing multiple playlists, each for a different rate.

The Rec-Radio script uses ffmpeg to record streams. Luckily ffmpeg deals with both Icecast/Shoutcast and HLS/DASH stream types.

### Codecs

The audio stream is compressed before it is transmitted from the server. Typically, either **mp3** streams or **aac(p)** streams. The terms mp3 and aac/aacp refer to the **codec** (coder/decoder) that is used to compress the stream data. A very few small, usually personal stations might use codecs such as ogg-vorbis, but the major broadcasters will stick with mp3 and aac. 

The Rec-Radio scripts use ffmpeg to record streams and will automatically convert all audio into .mp3 files.

### Bandwidth

The codec will be set by the station to provide a particular **bandwidth** on the network. Sometimes multiple streams are offered for a station, each at a different rate.

Bandwidth is specified in kilobits/second, often abbreviated to kb/s or kbps. A bandwidth of 24kbps is considered low bandwidth, whereas 192kbps is high bandwidth. Most streams fall between these numbers. The bandwidth defines audio quality. A 24kbps stream is rather poor quality, more often used for speech than music. A 128kbps stream is considered adequate for most types of music. A 192kbps stream sounds excellent. A 320kbps stream is more or less indistinguishable from CD quality.

*Note: the BBC limits rates for international listeners to 96kbps. Within the UK their rates go up to 320kbps.* Perhaps other international broadcasters take a similar approach.

## What is a stream URL, what is a playlist?

A stream URL (Universal Resource Locator) looks like any URL that we type into a browser. It might point to the location of a streaming server, and is then called a **direct URL**. Or it might point to the location of a **playlist** file.

The playlist file for Icecast/Shoutcast is simply a text file that contains one or more direct URLs and optionally some descriptive fields too. You can view in any simple text editor. The playlist usually has the suffix .m3u or .pls. Stations like to use playlist files because they provide indirection. Behind the scenes the station can change their streaming server location(s), or the number of servers, by updating the playlist file and without changing the stream URL that is visible to the public. A single station might provide several streams. For example, there might be separate streams for high bandwidth, low bandwidth, mp3, aac. Each will have its own playlist or direct URL. These playlist files are simple text files without any standard syntax and vary quite a bit in content. But all will contain one (or more) **direct URL** that points to the streaming server for the station.

The playlist file for HLS/DASH almost always has the suffix .m3u8. A file with the M3U8 file extension is a UTF-8 Encoded Audio Playlist file. They are plain text files that can be used by both audio and video players to describe where media files are located. the HLS method is described in RFC 8216 but the current status is "Informational".

See [Wikipedia: M3U and M3U8](https://en.wikipedia.org/wiki/M3U) for more details.

### Stream URLS

A URL has the form,

<http://domainname[:port][/path]>

The port number is optional (defaults to 80). The path is optional. The path might select a particular stream or it might point to a playlist file.

Examples of streaming URLs are,

- WGBH (m3u playlist): <http://audio.wgbh.org/otherWaysToListen/WGBH.m3u>
- WICN (pls playlist): <http://www.publicbroadcasting.net/wicn/ppr/wicn.pls>
- ConcertZender: (direct URL) <http://streams.greenhost.nl:8080/jazz>
- KJAZ.fm (pls playlist): <http://173.255.212.74:8000/listen.pls>
- KSDS (direct): <http://listen.jazz88.org/ksds.mp3>
- BBC World Service (HLS): <http://as-hls-ww-live.akamaized.net/pool_904/live/ww/bbc_world_service/bbc_world_service.isml/bbc_world_service-audio=96000.norewind.m3u8>

### Example playlists

First, examples of m3u/pls style playlists. In each the embedded direct URL is obvious.

***WGBH: WGBH.m3u***

```m3u
#EXTM3U
http://audio.wgbh.org:8000
```

***KJAZ.fm: listen.pls***

```m3u
[playlist]
NumberOfEntries=1
File1=http://173.255.212.74:8000/stream/1/
Title1=KJAZ.fm
Length1=-1
Version=2
```

Now, an example of a .m3u8 playlist for Radio France,

`curl https://stream.radiofrance.fr/fip/fip.m3u8`

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:PROGRAM-ID=0,BANDWIDTH=78000,CODECS="mp4a.40.2"
fip_lofi.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=0,BANDWIDTH=160000,CODECS="mp4a.40.2"
fip_midfi.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=0,BANDWIDTH=252000,CODECS="mp4a.40.2"
fip_hifi.m3u8
```

We see that there are three bandwidths available, each with the codec "mp4a". If you want to listen to the 160kbps stream ("midfi")

`curl https://stream.radiofrance.fr/fip/fip_midfi.m3u8`

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-MEDIA-SEQUENCE:246116
#EXT-X-TARGETDURATION:4
#EXT-X-START:TIME-OFFSET=0
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:03Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246116.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:07Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246117.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:11Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246118.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:15Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246119.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:19Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246120.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:23Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246121.ts
#EXT-X-PROGRAM-DATE-TIME:2023-02-25T22:38:27Z
#EXTINF:4.000,
/msl4/fip/prod1transcoder2/fip_aac_midfi_4_1676380219_246122.ts
```

There we see the list of audio segments, each a file containing a block of audio data with the suffix .ts. The player downloads the first segment file, starts to play it, and immediately continues downloading subsequent segments, buffering future audio. Also, before reaching the end of the list, the player will request a new playlist. The server is continuously producing updated playlist files for a live stream and will send it's most recent. The file names are numbered so that the player can spot gaps or overlaps. The player is always monitoring QOS (Quality of Service). If transmission is slow, the player might switch to a lower bandwidth stream, in this case "lofi". If the player keeps comfortably ahead, it might switch to the faster "hifi" stream.
