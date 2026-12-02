# Bandcamp Subsonic API

Bandcamp does not publish a method list for its Subsonic beta. This repo records what `https://bandcamp.com/api/subsonic` actually did on **2 December 2026**, checked with a Fan Settings username and password against the OpenSubsonic 1.16.1 method list.

The reference is [docs/bandcamp-subsonic-api.md](docs/bandcamp-subsonic-api.md).

The server identifies itself as `BandcampServer` 1.0, protocol `1.16.1`, `openSubsonic: true`. It advertises no OpenSubsonic extensions. These are the rules a client has to follow:

- Authenticate with a salted token (`u`, `t`, `s`). The same password sent as `p` or `enc:` makes library calls return an empty HTTP 500. `ping` returns ok either way, so it cannot check a login.
- Ask for JSON with `f=json`. `format=json` is ignored and the default body is XML.
- Call playlist reads and writes as `getPlaylist.view`, `createPlaylist.view`, `updatePlaylist.view`, and `deletePlaylist.view`. Without `.view` those four fall through to Bandcamp's private API.
- Browse with `getArtists`, `getArtist`, `getAlbum`, and `getAlbumList2`. `getAlbumList2` also returns some rows whose id is a track (`t:…`). `getAlbum` accepts those ids.
- Search with `search3` and always send `query=`, `artistCount`, `albumCount`, and `songCount`.
- Play audio with `stream`, then follow the 302. The file is MP3. `download` is not implemented.
- Read favorites with `getStarred`. `getAlbumList2?type=starred` returns the whole collection.

Regenerate the Fan Settings password after sharing it with anyone. It is not stored in this repo.
