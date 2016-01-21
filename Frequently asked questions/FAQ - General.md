### 1. Why is this plugin not listed in the "Channel Directory"?

Channels listed in the official "Channel Directory" are usually basic connectors to specific media websites. *trakt (for Plex)* doesn't fit the usual channel format, doesn't provide any media and requires many third-party libraries - so it doesn't really make sense to have this plugin in the official "Channel Directory".

**Note:** The plugin will be available from [UAS v2](https://forums.plex.tv/discussion/202282/unsupported-appstore-v2-as-in-totally-unsupported/p1) in a future update, watch the [ukdtom/UAS2Res#5](https://github.com/ukdtom/UAS2Res/pull/5) pull request for updates on this. 

----------------------

### 2. Which Operating Systems / Platforms are supported?


| Operating System   | i386       | x86-64                   | ARMv6 (hf)               | ARMv7 (hf)               |
|--------------------|------------|--------------------------|--------------------------|--------------------------|
| FreeBSD            | ucs2, ucs4 | ucs2, ucs4               | :heavy_multiplication_x: | :heavy_multiplication_x: |
| Linux              | ucs2, ucs4 | ucs2, ucs4               | ucs4                     | ucs4                     |
| OS X               | ucs2, ucs4 | ucs2, ucs4               | :heavy_minus_sign:       | :heavy_minus_sign:       |
| Windows            | ucs2       | :heavy_minus_sign:       | :heavy_minus_sign:       | :heavy_minus_sign:       |

Are we missing support for your Operating System / Platform? open an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/new) with the details and we can compile the native libraries to support your system. 

----------------------

### 3. Which Metadata Agents are supported?

| Name                | Key             | TV                       | Movies                   | Notes                                                                                                |
|---------------------|-----------------|:------------------------:|:------------------------:|------------------------------------------------------------------------------------------------------|
| AbsTVDB             | abstvdb         | :white_check_mark:       | :heavy_minus_sign:       |                                                                                                      |
| DVD Order           | thetvdbdvdorder | :white_check_mark:       | :heavy_minus_sign:       |                                                                                                      |
| Hama                | hama            | :heavy_multiplication_x: | :heavy_multiplication_x: | Planned ([#190](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/190)), requires mapping support |
| IMDb                | imdb            | :heavy_minus_sign:       | :white_check_mark:       |                                                                                                      |
| Media Center Master | mcm             | :white_check_mark:       | :heavy_multiplication_x: | Movie identifiers don't contain any imdb/tvdb id                                                     |
| The Movie Database  | themoviedb      | :heavy_multiplication_x: | :white_check_mark:       |                                                                                                      |
| TheTVDb             | thetvdb         | :white_check_mark:       | :heavy_minus_sign:       |                                                                                                      |
| XBMC .nfo Importer  | xbmcnfo(tv)     | :white_check_mark:       | :white_check_mark:       |                                                                                                      |

Are we missing support for your Metadata Agent? open an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/new) with a link to it and support can be added if it meets the technical requirements (it needs to expose a valid identifier that trakt.tv can accept).