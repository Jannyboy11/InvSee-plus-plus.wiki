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

The `offlineSupport` parameter allows you to ignore InvSee++'s configured value for `enable-offline-player-support` in the config.yml. When `true` is provided then InvSee++ will *always* try to create a SpectatorInventory, regardless of whether the player is online. This means you will never get a SpectateResponse that fails with reason OfflineSupportDisabled.

Similarly, when `offlineSupport` is `false`, then the InvseeAPI will *not* even bother trying to create an offline spectator inventory - you will **only** get a SpectateResponse that succeeds if the target player is online.

#### Mirror

Mirrors enable you to change the order of the slots in which admin players *see* the items. Let us draw a schematic first:

```
                              (target inventory)
                                      |
                                      |
                                      |
                    <spectates>       V                
   (admin player) ---------------> [Mirror]
          (image) <---------------
                    <reflects>
```
The Mirror warps the view of the admin player, while the real target inventory keeps its original item order. [Mirror](https://github.com/Jannyboy11/InvSee-plus-plus/blob/master/Spigot_Common/src/main/java/com/janboerman/invsee/spigot/api/template/Mirror.java) is defined as an interface with just 2 methods:
- `getIndex(slot)` - returns the index that the slot is mapped to.
- `getSlot(index)` - return the slot at the position of that index.
Both these methods are the duals of one-another, i.e. `java.util.Objects.equals(slot, getSlot(getIndex(slot)))` and `java.util.Objects.equals(index, getIndex(getSlot(index)))`.

It is possible to obtain the default indices of the built-in slot types with:
- `PlayerInventorySlot#defaultIndex()` -> `int`
- `EnderChestSlot#defaultIndex()` -> `int`
And the reverse is also possible:
- `PlayerInventorySlot#byDefaultIndex(int)` -> `PlayerInventorySlot`
- `EnderChestSlot#byDefaultIndex(int)` -> `EnderChestSlot`

The Slot type is parameterised - the concrete mirror implementation differs per SpectatorInventory type. MainSpectatorInventory uses slot type `PlayerInventorySlot`, whereas EnderSpectatorInventory uses `EnderChestSlot`.

By default, the order of items of a MainSpectatorInventory is as follows:
- 1st row (slots 0 through 8): Display the target's hotbar items (index 0 through 8).
- 2nd, 3rd and 4th row (slots 9 through 35): Display the target's other items in the 'storage' part of their inventory (index 9 through 35).
- 5th row (slots 36 through 41): Display the target's boots (slot 36), leggings (slot 37), chestplate (slot 38), helmet (slot 39), off-hand (slot 40) and curstor (slot 41).
- 6th row: Display the target's 'personal' items - the items that are in their crafting window, enchanting window, anvil, or any of the villager working stations. The number of slots used for this purpose can vary between 4 and 9 (slots 45 through 49/54).

**But** using a Mirror, we can change this perspective completely! Let us implement a Mirror that reverses the first four rows:

```java
    private final Mirror<PlayerInventorySlot> reverse1st4Rows = new Mirror<PlayerInventorySlot>() {
        @Override
        public Integer getIndex(PlayerInventorySlot slot) {
            int defaultIndex = slot.defaultIndex();
            if (0 <= defaultIndex && defaultIndex < 9) {
                return defaultIndex + 27;
            } else if (9 <= defaultIndex && defaultIndex < 18) {
                return defaultIndex + 9;
            } else if (18 <= defaultIndex && defaultIndex < 27) {
                return defaultIndex - 9;
            } else if (27 <= defaultIndex && defaultIndex < 36) {
                return defaultIndex - 27;
            } else {
                return defaultIndex;
            }
        }

        @Override
        public PlayerInventorySlot getSlot(int index) { //index is the 'warped' index.
            if (0 <= index && index < 9) {
                return PlayerInventorySlot.byDefaultIndex(index + 27);
            } else if (9 <= index && index < 18) {
                return PlayerInventorySlot.byDefaultIndex(index + 9);
            } else if (18 <= index && index < 27) {
                return PlayerInventorySlot.byDefaultIndex(index - 9);
            } else if (27 <= index && index < 36) {
                return PlayerInventorySlot.byDefaultIndex(index - 27);
            } else if (36 <= index && index < 54) {
                return PlayerInventorySlot.byDefaultIndex(index);
            } else {
                return null;
            }
        }
    };
```

When we use this mirror to create a MainSpectatorInventory, we get the following result:
![image](https://user-images.githubusercontent.com/27810652/211175165-02cc5c87-5ded-472a-8726-ab2d22ff433f.png)

We also note that EnderChestSlot has 54 enum constants, that is because the [Purpur](https://purpurmc.org/) server implemenation supports ender chests up to size 54! On regular CraftBukkit/Spigot/Paper, only the first 27 slots are used.

**Imporatant** Note that Mirrors only change the *perspective* of admin players - they DO NOT change the order of slots of the SpectatorInventory. This means it is completely safe to assume that `mainSpectatorInventory.getItem(PlayerInventorySlot.ARMOUR_BOOTS.defaultIndex())` will *always* return the ItemStack at the boots armour slot!

### Going one step further.

We've now learned how we can customise the default properties of spectator inventories, but it is also possible to customise those properties on a per-window basis! In other words, it is possible for two different admin players to spectate the same target player simultaniously, both using different inventory titles and mirrors!
To achieve this, use the Api methods:
- `InvseeAPI#spectateInventory(Player spectator, String targetName, String title, boolean offlineSupport, Mirror<PlayerInventorySlot> mirror)`
- `InvseeAPI#spectateEnderChest(Player spectator, String targetName, String title, boolean offlineSupport, Mirror<EnderChestSlot> mirror)`
Both of these methods return a CompletableFuture<Void>, meaning that the Api deals with NotCreatedReasons internally.

