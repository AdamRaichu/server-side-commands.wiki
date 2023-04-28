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