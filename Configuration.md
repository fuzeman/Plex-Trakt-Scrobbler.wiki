## Account
Create an account at http://trakt.tv if you don't already have one.

#### Username
*Your trakt.tv username*

#### Password
*Your trakt.tv password*

## Scrobble
*Scrobbling* updates your trakt profile while you are watching something in Plex.

#### Scrobble
*Enable/disable scrobbling*

#### Scrobble - Percentage
*When your watching progress of a video exceeds this percentage, "lock in" / confirm the scrobble*

## Sync
*Syncing* keeps your data in sync between Plex and trakt - publishing your collection, marking
previously watched media as "seen" and updating your ratings.

##### Sync options
 * **Disabled** - Do nothing
 * **Synchronize** - 2-way sync *(Pull + Push)*
 * **Pull** - Only pull trakt data into Plex
 * **Push** - Only push plex data to trakt

#### Sync - Watched
*Mark media as watched/seen*

(see "Sync options" above)

#### Sync - Ratings
*Update ratings on media*

(see "Sync options" above)

#### Sync - Ratings - Conflict resolution
*Method used to resolve rating conflicts between trakt and plex*

When a rating differs between trakt and Plex, which method should we use to pick
the rating that "wins".

 * **latest** *(default)* - Choose the latest/newest rating
 * **trakt** - Use the rating in trakt
 * **plex** - Use the rating in Plex

#### Sync - Collection
*Publish your collection to trakt*

(see "Sync options" above)

#### Sync - Clean collection
*Identify and remove items from your trakt collection that aren't in Plex any more*

#### Sync - Run after library updates
*Run a sync after your Plex library has been updated*

Runs a full sync when:
 * you click "Update Library" (in Plex/Web)
 * an "automatic" or "periodic" library update is triggered by Plex

#### Sync - Run every
*Runs a sync at a user-defined interval*

## Filter
Filters allow you to specify which users and clients should scrobble to your trakt.tv account,
they are usually required when you share your server with other people. Without any filters
activity from all connected users (local + remote) will be scrobbled to **your** trakt.tv account.

Filters are designed as an "allowed" list, so you specify the usernames, client names you would
like to scrobble, multiple values can be separated with commas.

#### Filter - myPlex users
*Plex account usernames to allow scrobbling from*

 * Requires you to be logged on each client
 * This filter may not function correctly for users without PlexPass

#### Filter - Clients
*Client names to allow scrobbling from*

Easiest way to find your clients name is opening [http://localhost:32400/clients](http://localhost:32400/clients) in your browser
and looking for an entry that looks like ```<Server name="<your client name>"```.

#### Filter - Sections
*Plex sections/libraries to scrobble*

Specify the names of sections/libraries, for example ```movies```, ```tv shows```, etc...

#### Filter - IP Networks
*IP Addresses or networks to allow scrobbling from*

Allows you to define specific addresses (```192.168.1.100```) or an entire network (```192.168.1.0/24```)
to allow scrobbling from.

**Note** - requires *Plex Media Server* v0.9.9.7 or later for this to work.

## Advanced

#### Matcher
*Matcher used when identifying episodes from file-names*

 * **Plex Extended** *(default)* - Extend episode matches with an internal matching library *(identifies multi-part episodes more accurately)*
 * **Plex** - Just use the episode as it's identified by Plex

#### Activity mode
*Set the mode used for fetching client watching activity*

 * **Automatic** *(default)* - Automatically determine the available activity mode.
 * **Logging** - Parse the ```Plex Media Server.log``` file for activity messages. *(higher CPU usage, supports legacy clients)*
 * **WebSocket** - Receive real-time activity notifications via the "Now Playing" API. *(PlexPass subscription is required)*

#### Logging - Write tracing events
*Enable/disable the writing of TRACE events to the log file, helps when debugging issues*
