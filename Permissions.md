## Command Permissions
Please see the [Command Usage](https://github.com/nbdSteve/ToolsPlus/wiki/Command-usage) page of this wiki for permission nodes for each of the plugins commands.<br>

**NOTE:** As of version 2 all permissions are configurable in the `permissions.yml` file

---

## Default permissions
```yaml
command:
  help: tools+.cmd.help
  reload: tools+.cmd.reload
  give: tools+.cmd.give

module:
  list: tools+.module.list
  reload: tools+.module.list
  info: tools+.module.info
  un-install: tools+.module.un-install
  install: tools+.module.install

tool:
  list: tools+.tool.list
  info: tools+.tool.info

gui:
  use: tools+.gui.use
  trench: tools+.gui.trench
```