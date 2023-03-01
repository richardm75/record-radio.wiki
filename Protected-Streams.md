## Protected Streams

Some stations protect their streams to limit access to subscribers, or to those using a licensed player, or to those using their own app. Commercial stations are doing this increasingly frequently these days. Occasionally the methods above will show that a stream is protected and therefore not accessible.

What indicates a protected stream? Typically (not always) the stream URL contains a clue, for example,

<http://streamserver.com/mystation?TokenId=123abc789xyz>

What often happens is this. When you press the Play button some code will contact the server and send credentials (e.g. username, password, player ID). The server will generate a (random) access token and send it back. Then all future requests to begin streaming must include the access token. A request without a valid token will be refused. Tokens typically have a limited life. They might be deleted from the server when an app terminates a connection (stops playing the stream), or when the token times out after a given period (2/4/8/24 hours).

If you discover a URL that looks as if it might be protected, be sure to test it repeatedly, across several days, to see that it continues to work.

### URL appears protected, but isn't

Some streams look as if they are protected while in fact they are not. When the direct stream URL is inspected we see a query string that looks like "?SessionID=12345678" or "?token=abcd1234". But if we use the URL without the query string we see that it works OK. Doing this should be checked several times across a few days before accepting the stream URL and entering it into the CMS.

An example is WVCD, where dev tools shows a direct URL like this,

<http://ice41.securenetsystems.net/WVCD?playSessionID=CBE91ACA-EBA9-8259-D105C01BE3058D0D>

But this URL works fine,

<http://ice41.securenetsystems.net/WVCD>

(It is not known why the playSessionID is included. Possibly to collect some statistics.)