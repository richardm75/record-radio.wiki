# Discovering stream URLs

There are several ways to discover a stream URL. It may be a direct URL or point to a playlist. Most of the time a playlist URL will end with one of these extensions: .pls, .m3u, .mp3 or .m3u8. But it might have no extension at all or in rare cases a different one. A stream address that ends with .pls or .m3u is almost always a playlist file. Check that it works and has an acceptable encoding type.

For HLS/DASH stations you will always give the script a .m3u8 playlist.

For Icecast/Shoutcast stations, you must provide a direct URL. If a station's web site only shows you a playlist, you will have to download it and extract the required direct URL. *Tip: if you download an m3u/pls style playlist file (right-click and "save target as") you can open the file in a text editor. Examples are shown above. The actual direct stream URL is in plain sight.*

After discovering a new stream URL always test it and identify its characteristics. Open your favorite player, select `File - Play URL...`, paste in the URL, and click on Open or Play. If it plays, you have a good URL.

Here are several ways to discover URLs, presented in order of difficulty.

## Easiest Methods

Often we can discover URLs from the station website. But these web sites might provide a shortcut,

- Find list of USA Radio Stations by City/State/Zip: <https://radio-locator.com/>
- Find Stream URL for stations worldwide: <https://www.radio-browser.info/>
    - Enter station in SEARCH box, click on M3U button, download/examine file.
- Find Stream URL for many station names worldwide: <https://streamurl.link/>
- Find Stream for any UK Radio Station: <http://www.radiofeeds.co.uk/default.asp>

### Look at the station web site,

1. If a station web site says **"click here**" or shows an **icon** to play a stream, hover the mouse over that and look at the browser status bar. If you see a stream URL, right click and select `copy link address`. The preferred icon is one that points to either "mp3" or "Winamp" (a lightning flash). Another useful icon is "iTunes".
2. Sometimes a web site has a help page called something like "*if you have trouble listening*" which will list the URLs or provide alternative icons/links.
3. Sometimes a web site has a FAQ page which lists their stream URL(s).
4. Also, in Help/FAQ look for any mention of "Internet Radios" which will require the same stream URL(s).

### How to determine the HLS stream URL for a BBC station

First, you may not need to do this at all. Instead, login to BBC Sounds on the BBC website. Most shows are available as podcasts. Select your show and subscribe to it. Past shows seem to be available to hear "on-demand" going back many weeks/months.

- An HLS station URL always points to a .m3u8 file
- A full station list is available at <http://www.radiofeeds.co.uk/other.asp>
- This list contains links for different speed transmissions.
  - *NOTE: outside the UK we are restricted to 48k and 96k speeds.*
- Select a link (yellow or red) in the right column. Click it and "Save As".
- Open the saved file in Notepad. The required link is usually the last line.
- IMPORTANT: before using the link make a necessary change: Change `audio%3d` to `audio=` (remove URL encoding)

## More Advanced Methods

### Stations carried by TuneIn

Many stations worldwide are carried by TuneIn. Unfortunately, as far as I know, their app does not permit us to schedule a recording in advance.

TuneIn has an unofficial API which we can use to discover station stream URLs. The base API is <http://opml.radiotime.com/>. Sadly, TuneIn has a same-origin policy, that forbids you to access the API via JavaScript. However, you are still able to make requests using cURL, Postman, or other such software. If you overuse it, you get a 403 response and are blocked until the next day. It is generous of TuneIn to open this to everyone, so please don't abuse it.

*Tip: Linux, Mac and Windows (DOS and Powershell) provide a built-in `curl` command for use in a command line terminal.*

Example: to search for station named "KPBS", use Search.ashx,

`curl -o tune.xml http://opml.radiotime.com/Search.ashx?query=KPBS`

This command provides an xml response in a text file called "tune.xml". The first `<outline>` line with attributes type="audio" and item="station" is probably the station name. But check to be sure, there will probably be other stations and shows. For example,

`<outline type="audio" text="KPBS-FM" URL="http://opml.radiotime.com/Tune.ashx?id=s34633" bitrate="128" reliability="87" guide_id="s34633" subtext="Here &amp; Now Anytime" genre_id="g3124" formats="mp3" show_id="p211" item="station" image="http://cdn-profiles.tunein.com/s34633/images/logoq.png?t=154845" current_track="Here &amp; Now Anytime" now_playing_id="s34633" preset_id="s34633"/>`

Pick out the id value. For KPBS-FM the id is "s34633". So, this time use Tune.ashx,

`curl "http://opml.radiotime.com/Tune.ashx?id=s34633"`

In this case the result in terminal is a playlist (.m3u or similar) with one or more stream URLs. In this case, a choice of two "direct" URLs.

- `http://kpbs.streamguys.tv/kpbs-mp3`
- `http://kpbs.streamguys1.com/kpbs-mp3`

Or, use json and get more detail e.g. bitrate,
`curl "http://opml.radiotime.com/Tune.ashx?id=s34633&render=json" | jq .`

Test the URL with your favorite player, e.g.
`mplayer http://kpbs.streamguys1.com/kpbs-mp3`

### Browser Development Tools

Browser tools let us look at the http traffic. So go to the web site for a station and click on their player, usually something like "Listen Now". The stream URL very often appears somewhere in the http messages. These days the preferred and best approach is to use browser development tools directly. For example,

- Open a page/window that contains a player (sometimes the player is in a pop-out window).
- Press F12 to start the browser developer tools (works for Chrome, Firefox, Edge/IE).
- Click on the Network tab, (You may be asked to refresh the page to get started.)
- Now press the Play button in the player. A list of network traffic will appear--maybe a deluge.
- Somewhere in the list you will find the stream URL(s).
  - There might be a request to fetch the playlist. These can be hard to spot, but we want this URL if it is shown.
    - *Tip: look in the **Type** column for **text**.*
  - There will almost certainly be a request to start playing from the streaming server.
    - *Tip: look in the **Type** column for **media**.*
  - Click on the URL to see details of the request
    - In the Request Header block, you can see the full request URL.
    - Also, for a media (direct) URL, look at the Response Header block to see the server type, codec (mp3/aac), bit rate.
- Test each likely candidate URL until you find the right one. (But watch out for Protected Streams, see below.)
- Sometimes a direct stream URL will contain a (long) argument list containing browser specific information. Most of the timethese arguments can be removed and the simple base URL works OK. We want the simplest URL that works.

If that doesn't work (rare), there is another approach using the Chrome browser (maybe others too). This method uses the browser log of all network traffic. The log contains everything, not just http messages.

- Open the Chrome browser
- Open an extra tab and type the URL **chrome://net-export**
- Select Option "include cookies and credentials".
- Click on button "**Start Logging to Disk**" and choose file location.
  - *Default file for Windows: Downloadschrome-net-export-log.json*
- Return to the station page, click Play. Immediately after music starts playing, click on Stop.
- On the Chrome log page, click on "**Stop Logging**". Then click on the link to the "netlog viewer".
- Click on the link to use the latest viewer.
- Choose the created file.
- Select Events in the left menu. Warning: there may be more than youexpect!
  - *Tip: enter the name of the station in the filter box.*

Alternatively try looking at the HTML source code for the player page. (For most browsers type Ctrl+U while looking at a page.) By observation find the place where the player is set up and look for something that seems to be a stream URL.

### Wireshark

The best known, full featured, heavy-duty, free, packet sniffer. Available for download on all platforms. This application is very detailed, and displays every packet. The answer *must* be in there somewhere. But it is not easy to interpret.

## Testing

Once you have decided the stream URL(s), be sure to test in some players and compare it with what you hear from the station website. When the results correspond, the URL is good.

