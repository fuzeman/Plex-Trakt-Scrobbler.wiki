[![](https://img.shields.io/scrutinizer/g/fuzeman/Plex-Trakt-Scrobbler/beta.svg?style=flat-square)]() [![](https://img.shields.io/scrutinizer/coverage/g/fuzeman/Plex-Trakt-Scrobbler/beta.svg?style=flat-square)]() [![](https://img.shields.io/scrutinizer/build/g/fuzeman/Plex-Trakt-Scrobbler/beta.svg?style=flat-square)]() [![](https://img.shields.io/github/issues/trakt/Plex-Trakt-Scrobbler.svg?style=flat-square)](https://github.com/trakt/Plex-Trakt-Scrobbler/issues)

#### Links
 - [Updates](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/193)
 - [Discussion](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/194)
 - [User configuration](Beta-v0.9.9-User-configuration) details

## Changes

[Full Diff](https://github.com/trakt/Plex-Trakt-Scrobbler/compare/v0.9.1.26...v0.9.9.1-beta)

#### Added

 - **Interface**
     - New "Messages" interface to display any plugin errors

#### Changed

 - **Authentication**
     - Implemented trakt.tv PIN authentication ([#188](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/188))
 - **Interface**
     - Updated "Sync" interface
         - Account thumbnails displayed in accounts menu
         - Account cover (from trakt.tv) is now displayed in the controls menu
 - **Scrobble (v2.0)**
     - Support for multiple users ([#177](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/177))
     - Implemented new event engine to determine session actions
     - Implemented new activity rules system ([#74](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/74))
 - **Sync (v2.0)**
     - Support for multiple users
     - Implemented playback progress syncing ([#168](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/168))
     - Implemented additional collection metadata syncing *(audio/video quality, resolution, etc..)* ([#167](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/167))
     - Faster and more efficent syncing
         - **Trakt**
             - Collection is cached locally to reduce trakt.tv API load
             - Collection changes discovered to speed up "Pull" sync
         - **Plex**
             - Collection is loaded directly from the sqlite database to reduce memory usage

## Notes

#### TODO

 - **Configuration**
     - ```Sync - Ratings - Conflict resolution```
     - ```Sync - Clean collection``` *(collection cleaning hasn't been implemented yet)*
     - ```Sync - Run after library updates```
     - ```Sync - Run every```
 - **Messages**
     - Display descriptive messages for common errors/exceptions
 - **Metadata**
     - AniDB support ([#190](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/190))
 - **Sync**
     - Playback progress changes aren't sent to trakt.tv *(requires trakt.tv API support)*
     - Show ratings aren't sent to trakt.tv
     - Playlist (Watchlist, Lists) syncing support ([#111](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/111))
     - Implement ```Cancel``` button on the sync controls menu
     - Implement ```changed``` and ```removed``` push data handlers
 - **Remote**
     - Finish new configuration interface *(for easier multi-user configuration)*
 - **Updater**
     - Build new self-updater to replace UAS

#### Known Issues

 - **Scrobble**
    - Currently watching items sometimes aren't visible on your trakt.tv profile *(until you pause, then resume the video)*
 - **Sync**
    - ```Global Filter - Libraries``` isn't being applied to syncs