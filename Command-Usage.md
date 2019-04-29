The base commands for Tools+ are: `t+`, `/nt`, `/tool`, `/tools` and `/toolsplus`. 

---
### Base / Gui Command
**`/t+`**, **`/nt`**, **`/tool`**, **`/tools`**, **`/toolsplus`**<br>
**Permission**: toolsplus.gui<br>
Will open the purchase tools gui for the player who issued the command.

---

### Help Command
**`/t+ h`**, **`/t+ help`**<br>
**Permission**: toolsplus.help<br>
Will send the player who issued the command the help message from the messages.yml.

---

### Reload Command
**`/t+ r`**, **`/t+ reload`**<br>
**Permission**: toolsplus.admin<br>
Will reload all of the configuration files and internal maps associated with the plugin.

---

### Give Command
**`/t+ g`**, **`/t+ give`**<br>
**Permission**: toolsplus.admin<br>
This command is used to give a player a tool based off of the tools.yml configuration.<br>
**Arguments**:<br>
**`/t+ g <player> <tool type> <item : damage value> <type id>`**
* `<player>`: String, the player who will receive this tool
* `<tool type>`: String, the type of tool to get from the tools.yml - valid entries are `multi`, `trench`, `sand`, `sell`, `tnt`, `lightning`, `harvester` and `tray`.
* `<item>`: String, the actual item that will be given to the player, this must be a valid Minecraft item. E.g. `diamond_pickaxe:0`, the `:0` is the damage value.
* `<type id>`: Integer, data from this configuration section will be used to fill the tool. E.g. `type id = 1` will get the configuration for the first tool for the respective section.

#### Extended commands
These are for adding custom modifiers and uses unique to that tool.<br>
The base command is: **`/t+ g <player> <tool type> <item : damage value> <type id> <starting modifier> <uses>`**<br>
**Arguments:**<br>
* `<starting modifier>`: Integer, the modifier to start on, this is the lore-id number from the configuration.
* `<uses>`: Integer, if the tool has uses, this will set the starting uses to be this number.
Both of these arguments can be left as null, they will just default back to what is set in the configuration for that tool.


---