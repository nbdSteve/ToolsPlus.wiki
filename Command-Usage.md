The base commands for Tools+ are: `grace` and `/sotw`. 

**Bypass permission**: grace.bypass<br>
This will bypass the event checks done by the plugin, players with this permission will be allowed to place TNT. However, the explosions will still be cancelled.

---
### Base / Grace Timer Query Command
**`/grace`**, **`/sotw`**<br>
**Permission**: grace.use<br>
Will send the player who issued the command a message with the formatted grace timer remaining.

---

### Help Command
**`/grace h`**, **`/grace help`**<br>
**Permission**: grace.help<br>
Will send the player who issued the command the help message from the messages.yml.

---

### Reload Command
**`/grace r`**, **`/grace reload`**<br>
**Permission**: grace.admin<br>
Will reload all of the plugin configuration files.

---

### Grace Start Command
**`/grace start`**<br>
**Permission**: grace.admin<br>
Will start the grace period, this will cause the counter to start counting down.

---

### Grace Stop Command
**`/grace stop`**<br>
**Permission**: grace.admin<br>
Will stop the grace period, this will cause the counter to stop counting down. The current timer will pause.

---

### Grace Toggle Command
**`/grace t`**, **`/grace toggle`**<br>
**Permission**: grace.admin<br>
Will toggle the grace period, this will cause the counter to start / stop counting down based on the current state of the grace period.

---