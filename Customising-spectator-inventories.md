### Customisations

The InvseeAPI provides several ways to customise the requested SpectatorInventory. This is done using simple method overloading. In the [previous article](https://github.com/Jannyboy11/InvSee-plus-plus/wiki/Basic-usage#creating-a-spectator-inventory) we saw `InvseeAPI#mainSpectatorInventory(String)` and `InvSeeAPI#EnderSpectatorInventory(String)` but there are more options. The most complete ones are:
- `InvSeeAPI#mainSpectatorInventory(String, String, boolean, Mirror)` and
- `InvseeAPI#enderSpectatorInventory(String, String, boolean Mirror)`.

If we spell out the parameter names we get:
- `mainSpectatorInventory(String targetName, String title, boolean offlineSupport, Mirror<PlayerInventorySlot> mirror)` and
- `enderSpectatorInventory(String targetName, String title, boolean offlineSupport, Mirror<EnderChestSlot> mirror)`.

Defaults for these values (other than the `targetName` of course) are provided by InvSee++, based on the config.yml file.

#### Title

This is as simple as it sounds. The `title` String provided will be the title that is shown to admin players when the inventory is opened through `adminPlayer.openInventory(spectatorInventory)`.

#### Offline support

The `offlineSupport` parameter allows you to ignore InvSee++'s configured value for `enable-offline-player-support` in the config.yml. When `true` is provided then InvSee++ will *always* try to create a SpectatorInventory, regardless of whether the player is online - you will never get a SpectateResponse that fails with reason OfflineSupportDisabled.

Similarly, when `offlineSupport` is `false`, then the InvseeAPI will *not* even bother trying to create an offline spectator inventory - you will **only** get a SpectateResponse that succeeds if the target player is online.

#### Mirror

This is a slightly more advanced topic.

