This page is dedicated to various documentation on RuneMate itself.

## CLI Usage

Supported arguments are described below:

```
-sdk (starts the bot in developer mode)
-login=username:password (auto logs you into the client)
-autostart=OSRS|RS3|PID:ALIAS:INTERNAL_ID|PUBLISHED_BOT_NAME) (auto starts a bot from command line)
-world="301" (selects a world to auto-login to)
-decorated (toggles game rendering for OSRS)
```

Example usage:

```
# RuneMate -sdk -login="changeme":"changeme"
[Debug] Java Home: /usr/local/bin/jre
[Debug] Java Version: 1.8.0_181 x64 (Oracle Corporation)
[Debug] Maximum Heap Size: 683MB
[Debug] RuneMate Version: 2.107.1
[Debug] Operating System: Linux x64
libGL error: failed to open drm device: No such file or directory
libGL error: failed to load driver: vmwgfx
00:00:00 INFO   The requested user 'changeme' could not be found.
...
```

## Known Issues

### X11 Errors

1. Can't connect to X11 window server using ':0' as the value of the DISPLAY variable.

This issues occurs when your local machine isn't running an X Server, which is required for the creation of graphical user-interface (GUI) windows. If you are running Linux / Debian distro, you should be able to resolve this by setting up an X Server and making sure it's running with the command: `xhost +local:$(id -un)`