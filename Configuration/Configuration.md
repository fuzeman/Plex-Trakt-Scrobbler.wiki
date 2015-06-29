#### Authentication PIN
*PIN to authenticate your trakt.tv account*

**Default:**
> (empty)

-------------------------------------------

#### Scrobble
*Automatically scrobble your currently watching media*

**Default:**
> Disabled


## Sync

#### Sync - Watched
*Mode for syncing watched states*

**Choices:**
> Disabled  
> Synchronize (Pull + Push)  
> Pull  
> Push  

**Default:**
> Synchronize (Pull + Push)

-------------------------------------------

#### Sync - Ratings
*Mode for syncing ratings*

**Choices:**
> Disabled  
> Synchronize (Pull + Push)  
> Pull  
> Push  

**Default:**
> Synchronize (Pull + Push)

-------------------------------------------

#### Sync - Ratings - Conflict resolution
*Method to resolve rating conflicts*

**Choices:**
> latest  
> trakt  
> plex  

**Default:**
> latest

-------------------------------------------

#### Sync - Playback Progress
*Mode for syncing playback progress*

**Choices:**
> Disabled  
> Synchronize (Pull + Push)  
> Pull  
> Push  

**Default:**
> Disabled

-------------------------------------------

#### Sync - Collection
*Mode for syncing collected media*

**Choices:**
> Disabled  
> Synchronize (Pull + Push)  
> Pull  
> Push  

**Default:**
> Disabled

-------------------------------------------

#### Sync - Clean collection
*Remove items from your trakt.tv collection that are missing from your plex libraries*

**Default:**
> Disabled

-------------------------------------------

#### Sync - Instant Actions
*Instantly update your trakt.tv profile on manual watched state changes*

**Default:**
> Enabled

-------------------------------------------

#### Sync - Run after library updates
*Automatically run a full sync when your plex library is updated*

**Default:**
> Disabled

-------------------------------------------

#### Sync - Run every
*Automatically run a full sync at the specified interval*

**Choices:**
> Disabled  
> 15 Minutes  
> 30 Minutes  
> Hour  
> 3 Hours  
> 6 Hours  
> 12 Hours  
> Day  
> Week  

**Default:**
> Disabled

## Advanced

#### Matcher
*Matcher used for parsing episode identifiers from file names*

**Choices:**
> Plex  
> Plex Extended  

**Default:**
> Plex Extended

-------------------------------------------

#### Activity mode
*Method to use for retrieving plex watching activity*

**Choices:**
> Automatic  
> Logging (Legacy)  
> WebSocket (PlexPass)  

**Default:**
> Automatic

## Global Filter

#### Global Filter - Users
*Comma-separated list of users that are allowed to scrobble*

**Default:**
> (empty)

-------------------------------------------

#### Global Filter - Client Names
*Comma-separated list of client names that are allowed to scrobble*

**Default:**
> (empty)

-------------------------------------------

#### Global Filter - Client IPs
*Comma-separated list of client IP addresses that are allowed to scrobble*

**Default:**
> *

-------------------------------------------

#### Global Filter - Libraries
*Comma-separated list of library names that are allowed to be scrobbled*

**Default:**
> *

## Logging

#### Logging - Events
*Minimum logging level for event messages (pyemitter)*

**Choices:**
> INFO  
> DEBUG  
> TRACE  
> WARNING  
> ERROR  

**Default:**
> INFO

-------------------------------------------

#### Logging - Database
*Minimum logging level for database messages (peewee, peewee_migrate)*

**Choices:**
> INFO  
> DEBUG  

**Default:**
> INFO

-------------------------------------------

#### Logging - Plugin
*Minimum logging level for plugin messages*

**Choices:**
> INFO  
> DEBUG  
> TRACE  
> WARNING  
> ERROR  

**Default:**
> INFO

-------------------------------------------

#### Logging - Libraries
*Minimum logging level for library messages (plex.py, plex.activity.py, plex.metadata.py, raven, requests, trakt.py)*

**Choices:**
> INFO  
> DEBUG  
> TRACE  
> WARNING  
> ERROR  

**Default:**
> INFO