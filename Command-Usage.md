The base commands for Tools+ are: `/t+`, `/nt`, `/tool`, `/tool+`, `/tools`, `/tools+` and `/toolsplus`. 

---
### Base / Gui Command
**`/t+`**, **`/nt`**, **`/tool`**, **`/tool+`**, **`/tools`**, **`/tools+`**, **`/toolsplus`**<br>
**Permission**: tools+.gui<br>
Will open the purchase tools Gui for the player who issued the command.

---

### Help Command
**`/t+ h`**, **`/t+ help`**<br>
**Permission**: tools+.help<br>
Will send the player who issued the command the help message from the messages.yml.

---

### Reload Command
**`/t+ r`**, **`/t+ reload`**<br>
**Permission**: tools+.admin<br>
Will reload all of the configuration files and internal maps associated with the plugin.

---

### Give Command
**`/t+ g`**, **`/t+ give`**<br>
**Permission**: tools+.admin<br>
This command is used to give a player a tool based off of the respective tools.yml / wands.yml configuration.<br>
**Arguments**:<br>
**`/t+ g <player> <tool type> <item : damage value> <type id>`**
* `<player>`: String, the player who will receive this tool
* `<tool type>`: String, the type of tool to get from the tools.yml - valid entries are `multi`, `trench`, `sand`, `sell`, `tnt`, `lightning`, `harvester`, `aqua`, `smelt`, `chunk` and `tray`
* `<item>`: String, the actual item that will be given to the player, this must be a valid Minecraft item. E.g. `diamond_pickaxe:0`, the `:0` is the damage value.
* `<type id>`: Integer, data from this configuration section will be used to fill the tool. E.g. `type id = 1` will get the configuration for the first tool for the respective section.

**Additional Arguments**:<br>
**`/t+ g <player> <tool type> <item : damage value> <type id> <starting modifier> <starting uses>`**
* `<starting modifier>`: Integer, if the tool has active modifiers you can set the starting using this argument, this will override the configuration file.
* `<starting uses>`: Integer, this applies to all of the wands, you can set the starting uses using this argument, this will override the configuration file.

**These arguments can be left as null if you do not want to change anything. For wands without modifiers make the starting uses argument the 6th rather than 7th entry in the command.**

---