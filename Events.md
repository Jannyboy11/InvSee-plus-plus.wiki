InvSee++ currently provides two events, in the package [`com.janboerman.invsee.api.event`](https://jannyboy11.github.io/InvSee-plus-plus/javadoc/com/janboerman/invsee/spigot/api/event/package-summary.html):
- [SpectatorInventorySaveEvent](https://jannyboy11.github.io/InvSee-plus-plus/javadoc/com/janboerman/invsee/spigot/api/event/SpectatorInventorySaveEvent.html)
- [SpectatorInventoryOfflineCreatedEvent](https://jannyboy11.github.io/InvSee-plus-plus/javadoc/com/janboerman/invsee/spigot/api/event/SpectatorInventoryOfflineCreatedEvent.html)

`SpectatorInventorySaveEvent` is called when the contents of a SpectatorInventory is saved to the data file of the target player. This happens when plugins call InvseeAPI#save(..), or when a spectator finishes spectating the SpectatorInventory and closes the window. Note that this event implements `Cancellable`, so other plugins can prevent a save from happening!

`SpectatorInventoryOfflineCreatedEvent` is called when a SpectatorInventory is created while the target player is offline. Use this to detect obtain the original contents of an offline player's inventory (or ender chest), before another plugin or spectator modifies it.<br>

To detect whether a SpectatorInventory targeting an _online_ player is opened, use Bukkit's InventoryOpenEvent:
```java
@EventHandler
public void onInventoryOpen(InventoryOpenEvent event) {
    if (event.getInventory() instanceof SpectatorInventory spectatorInventory) {
        //use spectatorInventory here
    }
}
```