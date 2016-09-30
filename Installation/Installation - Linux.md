**Table of Contents:**
 - **[Installation](#installation)**
	 - [Manual (Shell)](#install-manual-shell)

## Installation

### Install: Manual (Shell)

1. **Open home directory**

   ```shell
   cd ~
   ```

2. **Download latest version of the plugin**

   ```shell
   wget https://github.com/trakt/Plex-Trakt-Scrobbler/archive/master.zip -O Plex-Trakt-Scrobbler.zip
   ```

3. **Extract contents of the archive**

   ```shell
   unzip Plex-Trakt-Scrobbler.zip
   ```

4. **Stop Plex Media Server**

   ```shell
   /etc/init.d/plexmediaserver stop

   # or:
   service plexmediaserver stop
   ```

5. **Copy ```Trakttv.bundle``` into the ```Plug-ins``` directory**

   ```shell
   cp -r Plex-Trakt-Scrobbler-*/Trakttv.bundle "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/"
   ```

6. **Start Plex Media Server**

   ```shell
   /etc/init.d/plexmediaserver start

   # or:
   service plexmediaserver start
   ```