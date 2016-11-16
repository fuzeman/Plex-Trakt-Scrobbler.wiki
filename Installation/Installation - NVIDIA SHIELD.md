**Table of Contents:**
 - **[Requirements](#requirements)**
 - **[Installation](#installation)**
	 - [Unsupported AppStore (v2)](#install-unsupported-appstore-v2)
	 - [Manual](#install-manual)

*This guide has been derived from third-party sources (forum threads, other guides, etc..), so might have errors or missing information. If you find any problems with this guide please open an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues).*

## Requirements
 - NVIDIA SHIELD *(with root access)*
 - Network share *(used to copy the plugin onto the device)*

## Installation

*See issue [#334](https://github.com/trakt/Plex-Trakt-Scrobbler/issues/334) for more discussion on how to install the plugin on NVIDIA SHIELD devices.*

### Install: Unsupported AppStore (v2)

1. **PC:** Download the latest release of the WebTools plugin from [here](https://github.com/dagalufh/WebTools.bundle/releases/latest)

2. **PC:** Extract the downloaded ZIP archive and copy the `WebTools.bundle` folder to your network share

3. **SHIELD:** Mount network share via `Settings -> Device -> Storage & reset -> Network storage`

4. **PC:** Open a root shell on your shield device:

     - USB *(via [ADB][adb])*

        ```shell
        adb shell
        su
        ```

     - SSH *(via [PuTTY][putty] or [`openssh-client`][openssh-client], with [SSHDroid][sshdroid] or [SSHelper][sshelper] installed on shield device)*

        ```shell
        su
        ```

5. **SHIELD/SHELL:** Find the user and context for Plex Media Server:

    ```shell
    ps -Z | grep "com.plexapp.system"
    ```

    This command should return a line that looks something like:
    ```
    u:r:untrusted_app:s0:c512,c768 u0_a75 [...]
    ```

6. **SHIELD/SHELL:** Open a new shell as the user and context running Plex Media Server:

    ```shell
    su --context u:r:untrusted_app:s0:c512,c768 u0_a75
    ```

    Replace `u:r:untrusted_app:s0:c512,c768` and `u0_a75` with the correct values from the previous step

    **Note:** Ensure you check the shield interface, there may be a dialog displayed requesting root access.

7. **SHIELD/SHELL:** Copy the plugin from the network share to the `Plug-ins` directory:

    ```shell
    cp -r "/storage/<share>/WebTools.bundle" "/data/user/0/com.plexapp.mediaserver.smb/Plex Media Server/Plug-ins/"
    ```

8. **SHIELD:** Restart device

9. **PC:** Open the WebTools interface at `http://<SHIELD IP>:33400` or `http://<SHIELD IP>:33443` and login with your Plex.tv account

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/WebTools/login.png)

10. **PC:** Open the "Unsupported AppStore" module:

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/WebTools/uas.png)

11. **PC:** Find the "Trakt.tv" plugin listed under "Application", and click "Install":

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/WebTools/install.png)

12. **PC:** The "Trakt.tv" plugin should appear at `Plex/Web -> Channels` in about one minute. *(but can vary depending on the speed of your system)*

    *If the plugin doesn't appear after waiting a few minutes: the plugin may not be installed correctly, or has crashed on startup. Please post an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues) with the latest plugin [log file](https://github.com/trakt/Plex-Trakt-Scrobbler/wiki/Log-files) for support.*

13. **PC:** Configure the plugin by clicking on the plugin settings button at `Plex/Web -> Channels`:

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/PlexWeb/settings.png)


### Install: Manual

1. **PC:** Download the latest release of the Trakt.tv plugin

    [__Stable *(recommended)*__](https://github.com/trakt/Plex-Trakt-Scrobbler/archive/master.zip)
    [Beta](https://github.com/trakt/Plex-Trakt-Scrobbler/archive/beta.zip)
    [*Development*](https://github.com/trakt/Plex-Trakt-Scrobbler/archive/develop.zip)

2. **PC:** Extract the downloaded ZIP archive and copy the `Trakttv.bundle` folder to your network share

3. **SHIELD:** Mount network share via `Settings -> Device -> Storage & reset -> Network storage`

4. **PC:** Open a root shell on your shield device:

     - USB *(via [ADB][adb])*

        ```shell
        adb shell
        su
        ```

     - SSH *(via [PuTTY][putty] or [`openssh-client`][openssh-client], with [SSHDroid][sshdroid] or [SSHelper][sshelper] installed on shield device)*

        ```shell
        su
        ```

5. **SHIELD/SHELL:** Find the user and context for Plex Media Server:

    ```shell
    ps -Z | grep "com.plexapp.system"
    ```

    This command should return a line that looks something like:
    ```
    u:r:untrusted_app:s0:c512,c768 u0_a75 [...]
    ```

6. **SHIELD/SHELL:** Open a new shell as the user and context running Plex Media Server:

    ```shell
    su --context u:r:untrusted_app:s0:c512,c768 u0_a75
    ```

    Replace `u:r:untrusted_app:s0:c512,c768` and `u0_a75` with the correct values from the previous step

    **Note:** Ensure you check the shield interface, there may be a dialog displayed requesting root access.

7. **SHIELD/SHELL:** Copy the plugin from the network share to the `Plug-ins` directory:

    ```shell
    cp -r "/storage/<share>/Trakttv.bundle" "/data/user/0/com.plexapp.mediaserver.smb/Plex Media Server/Plug-ins/"
    ```

8. **SHIELD:** Restart device

9. **PC:** The "Trakt.tv" plugin should appear at `Plex/Web -> Channels` in about one minute. *(but can vary depending on the speed of your system)*

    *If the plugin doesn't appear after waiting a few minutes: the plugin may not be installed correctly, or has crashed on startup. Please post an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues) with the latest plugin [log file](https://github.com/trakt/Plex-Trakt-Scrobbler/wiki/Log-files) for support.*

10. **PC:** Configure the plugin by clicking on the plugin settings button at `Plex/Web -> Channels`:

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/PlexWeb/settings.png)


[adb]: https://developer.android.com/studio/index.html#downloads
[openssh-client]: https://packages.debian.org/sid/openssh-client
[putty]: http://www.putty.org
[sshdroid]: https://play.google.com/store/apps/details?id=berserker.android.apps.sshdroid&hl=en
[sshelper]: https://play.google.com/store/apps/details?id=com.arachnoid.sshelper&hl=en
