# Bandcamp Subsonic / OpenSubsonic API

Measured against the live server on **2 December 2026**. Bandcamp calls this an open beta and has changed it without a changelog. The July 2026 discussion is [opensubsonic#260](https://github.com/opensubsonic/opensubsonic.github.io/discussions/260). Several of those bugs are still here, and a few of the fixes announced later are not.

Server URL, as shown in Fan Settings:

```text
https://bandcamp.com/api/subsonic
```

Methods live under that root:

```text
https://bandcamp.com/api/subsonic/rest/<method>.view
```

A successful response is a Subsonic envelope:

```json
{
  "subsonic-response": {
    "status": "ok",
    "version": "1.16.1",
    "type": "BandcampServer",
    "serverVersion": "1.0",
    "openSubsonic": true
  }
}
```

`version` stays `1.16.1` for client versions `1.8.0`, `1.12.0`, `1.13.0`, `1.16.1`, `1.17.0`, and an empty `v`. The server does not return the Subsonic "client too old" or "server too old" errors.

`getOpenSubsonicExtensions` returns an empty list. `openSubsonic: true` means the envelope has those identity fields. It does not mean the OpenSubsonic extensions are implemented.

## How to call it

Generate a username and password in Bandcamp under Fan Settings → Subsonic. That pair is separate from the Bandcamp account password.

Token authentication is the one that works. `t` is the hex MD5 of the password concatenated with the salt, with no separator:

```bash
SALT=$(openssl rand -hex 4)
TOKEN=$(printf '%s' "${PASSWORD}${SALT}" | md5sum | awk '{print $1}')

curl -G 'https://bandcamp.com/api/subsonic/rest/getMusicFolders.view' \
  --data-urlencode "u=${USER}" \
  --data-urlencode "t=${TOKEN}" \
  --data-urlencode "s=${SALT}" \
  --data-urlencode 'v=1.16.1' \
  --data-urlencode 'c=MyClient' \
  --data-urlencode 'f=json'
```

GET and `application/x-www-form-urlencoded` POST both work for the methods that exist. POST is not advertised (`formPost` is absent from the extension list) and it does work.

| Auth | `ping` | `getMusicFolders` / `getLicense` |
| --- | --- | --- |
| `u` + `t` + `s` | 200 ok | 200 ok |
| `u` + plaintext `p` | 200 ok | empty HTTP 500 |
| `u` + `p=enc:` hex | 200 ok | empty HTTP 500 |
| wrong token, or no auth | 200 ok | empty HTTP 500 |

`ping` does not look at the password. A client that treats `ping` as a login check will accept bad credentials and then fail on the next call. Use `getMusicFolders` or `getLicense` to test a login. A failed login is an empty HTTP 500 from the Subsonic app, with no Subsonic error body and no error code 40.

JSON is opt-in. The parameter is `f=json`. `format=json` leaves the response as XML, including when the rest of the request is a valid token login. Omitting `f` also returns XML. `ping.view` with `f=json` is a fine connectivity check and nothing more.

Send the `.view` suffix on every method. It is optional for most of the methods that exist, and it is required for `getPlaylist`, `createPlaylist`, `updatePlaylist`, and `deletePlaylist`. Those four names without `.view` return HTTP 200 and the private-API body below, even with a valid token and a real playlist id. `getPlaylists` works with or without `.view`.

## Three kinds of answer

**Supported.** HTTP 200 and a `subsonic-response` with `status: ok`.

**Broken.** The Subsonic app handles the route, then returns `status: failed`, an empty payload, or a response in the wrong format.

**Absent.** The request never reaches the Subsonic app. HTTP 200, `Content-Type: application/json`, and this body:

```json
{"error": true, "error_message": "bad version"}
```

That text does not mean the `v` parameter was wrong. It is Bandcamp's private API rejecting a path it does not know. There is no `subsonic-response` element. The same body comes back for old and new values of `v`.

Subsonic errors that do come back use the usual envelope. Codes seen in this pass:

| Code | Message | When |
| --- | --- | --- |
| 0 | `unknown error` | Missing `id` on `getAlbum`, missing `query` on `search3`, `getSongsByGenre`, `unstar`, `star` with no id |
| 10 | `required parameter is missing` | `createPlaylist` with no `name` |
| 70 | `not found` | Unknown `a:` / `t:` / `pl:` id on `getAlbum`, `getSong`, `getPlaylist`, `updatePlaylist`, `deletePlaylist`. Also a bare number such as `id=1` |

Code 0 is doing too many jobs. Treat it as "this call did not work" and keep the method name.

`unstar` is the odd one out: with `f=json` it still answers `Content-Type: application/xml` and a failed envelope. Other failures honor `f=json`.

## Method matrix

Official clients named by Bandcamp are Amperfy, Feishin, and Submariner. The matrix is the server's, not those apps'.

### System

| Method | Result |
| --- | --- |
| `ping` | Supported. Does not check the password. |
| `getLicense` | Supported. `license` is `{ "valid": true }` only. |
| `getOpenSubsonicExtensions` | Supported, and the list is empty. Requires the same token as other methods. The spec asks for this method to be public; without a token it is an empty HTTP 500. |
| `tokenInfo` | Absent. |
| `getUser` | Supported. See [user and roles](#user-and-roles). |
| `getUsers`, `createUser`, `updateUser`, `deleteUser`, `changePassword` | Absent. |

### Browsing

| Method | Result |
| --- | --- |
| `getMusicFolders` | Supported. One folder, numeric `id` `1`, name `Collection`. |
| `getIndexes` | Supported, under the wrong JSON key. See [indexes](#getindexes-uses-the-wrong-wrapper). |
| `getMusicDirectory` | Absent. There is no file-tree browse. |
| `getGenres` | Supported. Hundreds of rows. The name is the JSON field `value`. |
| `getArtists` | Supported. |
| `getArtist` | Supported. Includes `roles` and an `album` array. |
| `getAlbum` | Supported. Also accepts a `t:` id from the album list. |
| `getSong` | Supported. Fewer fields than a song nested in `getAlbum`. |
| `getArtistInfo` | Routed. The sampled artist came back as `"artistInfo": {}`. |
| `getArtistInfo2` | Absent. |
| `getAlbumInfo`, `getAlbumInfo2` | Absent. |
| `getTopSongs` | Routed. The sampled artist came back as `"topSongs": { "song": [] }`. |
| `getSimilarSongs`, `getSimilarSongs2` | Absent. |
| `getVideos`, `getVideoInfo` | Absent. |

### Lists and search

| Method | Result |
| --- | --- |
| `getAlbumList2` | Supported for some `type` values. See [album lists](#album-lists). |
| `getAlbumList` | Absent. Use `getAlbumList2`. |
| `getSongsByGenre` | Broken. A real genre from `getGenres` returns error 0. `getAlbumList2?type=byGenre` with a real genre does filter. |
| `getRandomSongs` | Absent. Use `getAlbumList2?type=random`. |
| `getNowPlaying` | Absent. |
| `getStarred` | Supported. Empty lists come back as empty arrays for `artist`, `album`, and `song`. |
| `getStarred2` | Absent. Still absent, despite the July 2026 note that it had been added. |
| `search3` | Supported, with required parameter quirks. See [search](#search3). |
| `search`, `search2` | Absent. |

### Playlists

| Method | Result |
| --- | --- |
| `getPlaylists` | Supported, with or without `.view`. |
| `getPlaylist` | Supported only as `getPlaylist.view`. Unknown id is error 70. Entry count matched `songCount` on the playlist that had tracks. |
| `createPlaylist` | Route exists only as `createPlaylist.view`. No `name` returns error 10. A real create was not sent. |
| `updatePlaylist` | Route exists only as `updatePlaylist.view`. Unknown `playlistId` is error 70. A real update was not sent. |
| `deletePlaylist` | Route exists only as `deletePlaylist.view`. Unknown id is error 70. A real delete was not sent. |

### Audio and pictures

| Method | Result |
| --- | --- |
| `stream` | Supported. HTTP 302, then MP3 on `t4.bcbits.com`. `format` and `maxBitRate` do not change the file. |
| `download` | Absent. `getUser` also reports `downloadRole` as `"false"`. |
| `hls` | Absent. |
| `getCoverArt` | Supported. HTTP 302 to a JPEG on `f4.bcbits.com`. `size` is ignored. |
| `getLyrics`, `getLyricsBySongId` | Absent. |
| `getCaptions`, `getAvatar` | Absent. |

### Stars, ratings, scrobbles

| Method | Result |
| --- | --- |
| `star` | Route exists. No id is error 0. An unknown `t:` id returns `status: ok` and does not show up in `getStarred`. A real star was not written. |
| `unstar` | Broken on the unknown-id probe: error 0, and the body is XML even with `f=json`. A real unstar was not sent. |
| `setRating` | Absent. No `userRating` field on songs or albums. |
| `scrobble` | Route exists. An unknown id returns `status: ok`. Nothing in the API reads scrobbles back (`getNowPlaying` is absent), so this pass cannot show that a play was stored. |

### Everything else

Absent, all of them:

- Shares: `getShares`, `createShare`, `updateShare`, `deleteShare`
- Podcasts: `getPodcasts`, `getNewestPodcasts`, `getPodcastEpisode`, `refreshPodcasts`, `createPodcastChannel`, `deletePodcastChannel`, `deletePodcastEpisode`, `downloadPodcastEpisode`
- Jukebox: `jukeboxControl`
- Internet radio writes. `getInternetRadioStations` itself is supported and returns `{ "internetRadioStation": [] }`. `createInternetRadioStation`, `updateInternetRadioStation`, and `deleteInternetRadioStation` are absent.
- Chat: `getChatMessages`, `addChatMessage`
- Bookmarks and play queue: `getBookmarks`, `createBookmark`, `deleteBookmark`, `getPlayQueue`, `savePlayQueue`, `getPlayQueueByIndex`, `savePlayQueueByIndex`
- Scanning: `getScanStatus`, `startScan`
- OpenSubsonic extras: `findSonicPath`, `getTranscodeDecision`, `getTranscodeStream`, `reportPlayback`

`savePlayQueue` and `startScan` were not called with a valid token, because a stub implementation could still wipe a queue or start a scan. They are absent in the sense that an unauthenticated request never reaches the Subsonic app. Every other "absent" row above was repeated with a valid token and still returned `bad version`.

## Ids

Ids are strings with a prefix. A bare number is error 70.

| Prefix | Used for |
| --- | --- |
| `b:` | Artist. `getArtist`, and `artistId` on albums and songs. |
| `a:` | Album. `getAlbum`, and `albumId` on songs. |
| `t:` | Track. `getSong`. Also appears as an album-list id. |
| `pl:` | Playlist. |
| `ca:` | Release cover. `getCoverArt`. |
| `ci:` | Artist or playlist image. `getCoverArt` accepts it too. |

`getAlbumList2` mixes `a:` and `t:` in one list. The `t:` rows seen here had `songCount` 1. `getAlbum` on that track id returns a one-song album. `getSong` on the same id returns a song with no `album`, `albumId`, or `track`. Clients that assume every album-list id starts with `a:`, or that every `getSong` has an album, will drop these tracks.

`getMusicFolders` uses a JSON number, not a string:

```json
{ "musicFolders": { "musicFolder": [{ "id": 1, "name": "Collection" }] } }
```

Passing `musicFolderId=1` to `getIndexes` and `getAlbumList2` is accepted. There is only one folder, so clients can ignore folders and browse the ID3 methods directly.

Lists of one item are still JSON arrays (`musicFolder`, genres, album-list rows). Clients do not have to unwrap a lone object.

## getIndexes uses the wrong wrapper

`getArtists` returns `artists`, as the spec says. `getIndexes` returns the same artists under `index`, which is the child name, not the method's wrapper. The spec's wrapper is `indexes`. `ignoredArticles` is an empty string on both, so a leading "The" is its own bucket.

```json
{
  "subsonic-response": {
    "status": "ok",
    "index": {
      "ignoredArticles": "",
      "index": [
        { "name": "A", "artist": [] }
      ]
    }
  }
}
```

Artist objects from either method carry `id`, `name`, `albumCount`, `coverArt`, and `artistImageUrl`. The image URL is a public `https://f4.bcbits.com/...` link. `getArtist` adds `roles` (the sampled artist had `artist`, `albumartist`, and `composer`) and an `album` array. It does not include `starred`. `search3` artists do include `starred`, and on this account the value was JSON `null`.

## Album lists

`getAlbumList2` honors `size` and `offset`. `size=500` returned the whole unfiltered collection in one response, so there is no smaller hidden page cap at 500. `offset=0` and `offset=1` with `size=1` return different ids.

| `type` | What came back |
| --- | --- |
| `alphabeticalByName` | The whole collection. |
| `alphabeticalByArtist` | Rows, in artist order. |
| `newest` | The whole collection, in a different order from alphabetical. |
| `random` | A sample, which can be shorter than `size`, and can include `t:` ids. |
| `byGenre` | A real subset when `genre` is a `value` from `getGenres`. |
| `starred` | The whole collection again, in its own order. No row had a `starred` field. `getStarred` was empty at the same time. |
| `recent` | Empty success. |
| `frequent` | Empty success. |
| `highest` | Empty success. |
| `byYear` | Empty success for `fromYear=1990` and `toYear=2026`, a range that covers the collection. |
| any other string | Empty success. Same shape as a filter that matched nothing. |

An album-list row has `id`, `name`, `artist`, `coverArt`, `songCount`, `duration`, `created`, `genre`, and `playCount`. It has no `year`, `artistId`, or `starred`.

`getGenres` rows are `{ "value", "songCount", "albumCount" }`. `value` is the standard JSON mapping of the XML element's text, so there is no `name` on a genre. `getAlbum` uses a different shape for the same idea: `genres` is a list of `{ "name" }`, and that list can contain the same name twice. The album also has a single `genre` string.

## search3

`search3` works when the query parameter is present with an equals sign. `query=` (empty) is a successful broad search and fills the requested counts. `query=zzzzqqqprobe` is a successful empty search. Omitting `query`, or sending the name with no equals sign (`query&…`), returns error 0.

Counts do not default the way the spec describes (20 of each). Omitting `artistCount`, `albumCount`, and `songCount` returned **0 artists, 0 albums, and 100 songs**. Clients that leave the counts off will look like a song-only search. Send all three.

Search albums do not include `artist`. They have `artistId`, plus `name`, `title`, `album`, `parent`, `year`, `genre`, `songCount`, `duration`, `playCount`, `coverArt`, `isDir`, and `created`. Album-list rows have `artist` and do not have `year`. A search UI has to join the artist or live with a blank line.

`created` on a search album was midnight (`00:00:00 GMT`). `created` on an album-list row had a time of day. Same format, different clocks. See [dates](#dates).

## Songs

Use the song nested in `getAlbum` when the client needs file size or bitrate. `getSong`, `search3` songs, and `getPlaylist` entries omit those.

| Field | Song inside `getAlbum` | `getSong`, search song, playlist entry |
| --- | --- | --- |
| `id`, `title`, `album`, `artist`, `track`, `year` | yes | yes, except a standalone `t:` song from the album list, which has no `album`, `albumId`, or `track` |
| `albumId`, `artistId`, `coverArt` | yes | yes, with the same standalone exception for `albumId` |
| `duration` | integer seconds | integer seconds |
| `suffix` | `mp3` | `mp3` |
| `contentType` | `audio/mpeg` | `audio/mpeg` |
| `type` | `music` | `music` |
| `isDir`, `isVideo` | bool | bool |
| `parent`, `created`, `genre`, `size`, `bitRate` | yes | no |

`size` and `bitRate` are integers. `stream?format=flac` and `stream?format=raw&maxBitRate=0` both redirected to the same kind of MP3 as a plain `stream` (frame header `ff fb`, `Content-Type: audio/mpeg` on the CDN, `Range` honored). The API did not return a lossless file for those requests.

`getAlbum` itself has `id`, `name`, `artist`, `artistId`, `coverArt`, `songCount`, `duration`, `created`, `genre`, `genres`, and `song`. It does not have `playCount`, `year`, or `starred`. `songCount` matched the `song` array on the albums opened here.

Playlist entries match the thin song shape. `coverArt` on the playlist object is optional. `owner` is the Subsonic username. `public` is a JSON bool. `created` and `changed` use the same date format as albums.

## Audio and cover art

`stream` responds like this:

```text
HTTP/2 302
content-type: no-store
location: https://t4.bcbits.com/...
accept-ranges: bytes
```

`content-type: no-store` is the header value on that 302. It is not an audio type. Follow `Location`. The CDN answers `206` with `Content-Type: audio/mpeg` for a `Range: bytes=0-1023` request. Do not send the Subsonic token to the CDN host. The redirect URL is the credential for that file.

`getCoverArt` is the same pattern: 302 to `https://f4.bcbits.com/...jpg`, body is a JPEG (`ff d8 ff`). `size=50` and `size=300` produced the same `_16.jpg` path. Cache one rendition. Artist records also carry `artistImageUrl` on `f4.bcbits.com`, which can be shown without calling `getCoverArt`.

`download.view` is the absent-method body, not a file.

## User and roles

`getUser?username=<the token's user>` returns that username, `email` as `""`, and every role as the **string** `"true"` or `"false"`.

On this account the only `"true"` role was `streamRole`. `downloadRole` and `playlistRole` were `"false"`. Playlist reads work anyway, so the role strings are not a capability list. `scrobblingEnabled` is also the string `"false"`.

Omitting `username` still returns `status: ok`, with `username` set to `""` and the same role strings. Pass the username.

## Dates

Timestamps are not ISO 8601. The shape is:

```text
dd Mon yyyy HH:MM:SS GMT
```

Example pattern: `02 Aug 2024 19:34:17 GMT`. A strict ISO parser will reject every `created`, `starred`, and `changed` value. Clients that already tolerate RFC 2822 dates will accept these.

## What a client can rely on

1. Server URL `https://bandcamp.com/api/subsonic`, protocol 1.16.1, token auth, `f=json`, and the `.view` suffix.
2. Login check against `getMusicFolders` or `getLicense`. Treat an empty HTTP 500 as a bad login.
3. One music folder. Browse with `getArtists` → `getArtist` → `getAlbum`, or with `getAlbumList2` types `newest`, `alphabeticalByName`, `alphabeticalByArtist`, `random`, and `byGenre`.
4. Open `t:` ids from that list with `getAlbum`.
5. `search3` with an explicit `query=` and explicit counts.
6. `getPlaylists` and `getPlaylist.view`.
7. `getStarred` for favorites. Build stars only if the product can tolerate `unstar` failing.
8. `getCoverArt` by following the redirect, or `artistImageUrl` directly.
9. `stream` by following the redirect. Decode MP3. Ignore `format` and `maxBitRate`.

Treat these as unsupported until a later probe says otherwise: `getStarred2`, `search` / `search2`, `getAlbumList`, `download`, `hls`, lyrics, ratings, `getSongsByGenre`, album-list types `recent` / `frequent` / `highest` / `byYear` / `starred`, file-browser methods, podcasts, shares, bookmarks, chat, jukebox, and the OpenSubsonic extension methods.

This pass did not create, rename, or delete a playlist, and did not star, unstar, or scrobble a real track. Those write routes answer like implemented Subsonic methods when given a missing or unknown id, which is not a substitute for a successful write.
