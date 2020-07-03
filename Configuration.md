For detailed configuration help please join the [Discord](https://discord.gg/j6Yj5B8) or have a look at the plugins [default configuration](https://github.com/nbdSteve/ToolsPlus/tree/master/src/main/resources) for more information. The rest of the information on here will list different variables that can be used for the plugins various configuration sections.

---

## Currency Types
This is for any section of the configuration that says `currency:`
```yaml
'vault' # Hooks into the server's economy and charges the player the desired amount.
'blocks-mined' # Checks if the players tool has mined the specified amount of blocks, the blocks will not be deducted from the tool.
'xp-raw' # Charges the player the specified amount of raw experienc.
'xp-level' # Charges the player the specified amount of experience levels.
```

---

## Tool Types
This is used for defining a tool file, this is for the `type:` section.
```yaml
'tray' # Mines only blocks specified in `config\tray.yml`.
'trench' # Mines ever block except those specified in `config\trench.yml`.
'aqua'
'chunk'
'sell'
'sand'
'harvester'
'craft'
'smelt'
'tnt'
'lightning'
```
