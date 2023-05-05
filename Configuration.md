This file details configuration of the mod.

# Global

Values not attached to a specific command.

## `CONFIG_FILE_VERSION`

A value used internally to update configuration from previous versions. Do not edit.

| Value | Mod Version |
| :---: | :---: |
| `1` | `1.1.0` |
| `1.1` | `1.2.0` |

# /freeze

## `cmds.freeze.permissionLevel`

| | |
| --- | --- |
| Default | `2` |
| Possible Values | See [Permission Level][wiki/perm] |

Controls the required permission level to use `/freeze`. Defaults to 2.

## `cmds.freeze.logUsage`

| | |
| --- | --- |
| Default | `true` |
| Possible Values | `true`/`false` |

Controls whether the mod logs a message to the server console. Message is in the format `<username> froze you.`. When run from the server console `username` is `Server` (as of fabric server software 1.19.3: `fabric-server-mc.1.19.3-loader.0.14.17-launcher.0.11.2.jar`).

# /track

## `cmds.track.permissionLevel`

| | |
| --- | --- |
| Default | `2` |
| Possible Values | See [Permission Level][wiki/perm] |

Controls the required permission level to use `/track`. Defaults to 2.


[wiki/perm]: https://minecraft.fandom.com/wiki/Permission_level#Java_Edition_2