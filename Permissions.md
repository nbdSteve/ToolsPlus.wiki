## Command Permissions
Please see the [Command Usage](https://github.com/nbdSteve/ToolsPlus/wiki/Command-usage) page of this wiki for permission nodes for each of the plugins commands.

---

## Configuration Gui Permissions
In order to view the configuration guis for tools, these are opened by right-clicking and holding shift with the tool in hand, players will need the permission node for the respective gui. Here is the list of permission nodes:

* Multi Tool Configuration Gui: `tools+.config-gui.multi`
* Harvester Tool Configuration Gui: `tools+.config-gui.harvester`
* Chunk Tool Configuration Gui: `tools+.config-gui.chunk`
* Aqua Wand Configuration Gui: `tools+.config-gui.aqua`
* Sell Wand Configuration Gui: `tools+.config-gui.sell`
* Tnt Wand Configuration Gui: `tools+.config-gui.tnt`

---

## Purchase Gui Permissions
If you would like to enable the advanced Gui permissions please set this to true in your tools+.yml
```yaml
# Enable gui permissions
gui-permissions: false
```
Permission nodes to buy each tool are based off of the tool ID in the **purchase-gui.yml** not the tools.yml / wands.yml

* Trench Tool purchase Gui: `tools+.gui.trench`
  * Trench tool with ID 1 in the purchase-gui.yml file: `tools+.gui.trench.1`<br>
  *This permission is the same for more tools, and different tool types, just substitute trench with the respective tool type.*
* Multi Tool purchase Gui: `tools+.gui.multi`
* Tray Tool purchase Gui: `tools+.gui.tray`
* Tnt Wand purchase Gui: `tools+.gui.tnt`
* Aqua Wand purchase Gui: `tools+.gui.aqua`
* Chunk Wand purchase Gui: `tools+.gui.chunk`
* Sell Wand purchase Gui: `tools+.gui.sell`
* Smelt Wand purchase Gui: `tools+.gui.smelt`