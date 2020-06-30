The base commands for Tools+ are: `/t+`, `/tools`, `/toolsplus`. 

## Basic Commands

---
### Base Command
**`/t+`**<br>
**Default Permission**: tools+.cmd.help<br>
Displays the help message for the plugin.

---

### Help Command
**`/t+ h`**, **`/t+ help`**<br>
**Default Permission**: tools+.cmd.help<br>
Displays the help message for the plugin.

---

### Reload Command
**`/t+ r`**, **`/t+ reload`**<br>
**Default Permission**: tools+.cmd.reload<br>
Will reload all of the configuration files and internal maps associated with the plugin.

---

### Give Command
**`/t+ g`**, **`/t+ give`**<br>
**Default Permission**: tools+.cmd.give<br>
**Arguments**:<br>
* `<player>`: String, the player who will receive this tool.
* `<tool name>`: String, this is the name of the tools .yml file in the `tools` folder.
* `<amount>`: Integer, this can be any number that is greater than 1, if this argument is not set the default amount will be 1.
This command will give the specified player the desired tool.
---

## Module Commands

---

### List Command
**`/t+ m l`**, **`/t+ module list`**<br>
**Default Permission**: tools+.module.list<br>
Lists all of the tool modules installed on the server.

---

### Info Command
**`/t+ m i`**, **`/t+ module info`**<br>
**Default Permission**: tools+.module.info<br>
**Arguments**:<br>
* `<module name>`: String, the name of the module (e.g. trench).
Shows relevant information about the specified module.

---

### Reload Command
**`/t+ m r`**, **`/t+ module reload`**<br>
**Default Permission**: tools+.module.reload<br>
**Arguments**:<br>
* `<module name>`: String, the name of the module to be reloaded (e.g. trench), if this is not specified all modules will be reloaded.
Reloads the specified module, or all modules if the module name argument is unset.

---

### Install Command
**`/t+ m ins`**, **`/t+ m add`**, **`/t+ module install`**<br>
**Default Permission**: tools+.module.install<br>
**Arguments**:<br>
* `<module name>`: String, the name of the module to be installed (e.g. trench).
Installs the specified tool module.

---

### Uninstall Command
**`/t+ m u`**, **`/t+ m ui`**, **`/t+ m rem`**, **`/t+ m remove`**, **`/t+ module uninstall`**<br>
**Default Permission**: tools+.module.un-install<br>
**Arguments**:<br>
* `<module name>`: String, the name of the module to be uninstalled (e.g. trench).
Uninstalls the specified tool module.

---

## Tool Commands

---

### List Command
**`/t+ t`**, **`/t+ tool`**, **`/t+ tools`**<br>
**Default Permission**: tools+.tool.list<br>
Lists all of the configured tools that are loaded on the server.

---

### Info Command
**`/t+ t i`**, **`/t+ tool info`**<br>
**Default Permission**: tools+.tool.info<br>
**Arguments**:<br>
* `<tool name>`: String, the name of the tools .yml file that you want information about (e.g. trench3).
Shows relevant information about the specified tool.

---