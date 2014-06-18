## Reporting an issue
When reporting an issue we require some information to help identify what
it causing the issue.

Ideally we need:
 - Trace events enabled *(not required, but it helps)*
 - Log files that span the time when the issue was happening

So, if the issue happened over ~10 hours ago you may need to reproduce the
issue locally again then upload the log file (to [Dropbox](https://www.dropbox.com), [Pastebin](http://pastebin.com), etc...).

A new issue can be opened with the [new issue](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/new) form.

### Trace events
Enabling trace events provides a lot more detail to what is happening and
helps when we try debug your issue.

See [Logging - Write tracing events](Configuration#logging---write-tracing-events) for more details on this option.

### Log Files
*https://support.plex.tv/hc/en-us/articles/201106148-Channel-Log-Files*

### Windows

**Windows XP, Server 2003**

    %USERPROFILE%\Local Settings\Application Data\Plex Media Server\Logs\PMS Plugin Logs\com.plexapp.plugins.spotify2.log

**Windows Vista, 7, 8**

    %LOCALAPPDATA%\Plex Media Server\Logs\PMS Plugin Logs\com.plexapp.plugins.spotify2.log

### OS X

    ~/Library/Logs/PMS Plugin Logs/com.plexapp.plugins.spotify2.log

### Linux

    $PLEX_HOME/Library/Application Support/Plex Media Server/Logs/PMS Plugin Logs/com.plexapp.plugins.spotify2.log
