## /freeze

| | |
| --- | --- |
| Required [Permission Level](https://minecraft.fandom.com/wiki/Permission_level) (Configurable) | 2 |

### Syntax/Examples

```mcfunction
freeze <player: (String or Target Selector)> <duration: Integer>

# Freeze AdamRaichu for 30 seconds:
freeze AdamRaichu 30

# Freeze the nearest player for 10 minutes.
freeze @p 600
```

### Effect

This command gives the following effects to the player specified for the duration (in seconds) specified.

| Effect | Level |
| --- | --- |
| Slowness | 7 |
| Mining Fatigue | 10 |
| Jump Boost | -5 |
| Blindness | N/A |
| Weakness | 20 |

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/tip.svg">
>   <img alt="Tip" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/tip.svg">
> </picture><br>
>
> To unfreeze a player, run the command `/effect clear <player>` (removes all effects).