# Controller Firmware Updates
It is possible to update the controller firmware from within FHEM with the `set`command `fw_update`. The command will check the version of the target firmware and will only install it if it differs from the currently installed firmware. Use parameter `force` to skip this check.
The parameter `url` is optional. If it is ommitted then the default URL configured in `ota/url` is used.
The FHEM reading `lastFwUpdate` will contain status information about the firmware update.

**Syntax:**
```
set <device> fw_update [<url>] [<force>]
```

You can use a devspec to update all of your controllers with a single command:
```
set TYPE=LedController fw_update <url>
```
