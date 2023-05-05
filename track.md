## /track

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> This page describes a feature that has not been released yet.

| | |
| --- | --- |
| Required [Permission Level](https://minecraft.fandom.com/wiki/Permission_level) (Configurable) | 2 |

### Syntax/Examples

```mcfunction
track <player: (String or Target Selector)>
```

### Effect

Gives whoever ran the command a lodestone compass which points to the location of `player`. **Do note that the position of the compass does not update automatically**. Right click to update the position of the compass.

### Limitations

- As of version `1.2.0`, the compass points to a position in the overworld, regardless of the dimension of the tracked player.
- As of version `1.2.0`, there is a bug regarding tracking players after they leave the world. The method I used to track players was to store their Entity ID in the compass NBT data. Unfortunately, after I restarted the server, the player's id changed. If there is no entity with the player's old id, it gives the player who triggered the compass a message in chat, and logs a warning in the server console. However, if an entity does exist with that id, even if it is not a player, no error is thrown and it tracks that entity instead.