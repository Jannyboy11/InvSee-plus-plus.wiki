## Basic usage

### Creating a spectator inventory

Creating a spectator inventory can be done in several ways, they will be listed below.

#### I don't care whether the target player is online or not.
To obtain the spectator inventory for the target, regardless whether the player is online or not, you can use the following snippet:

```java
import com.janboerman.invsee.spigot.api.InvseeAPI;
import com.janboerman.invsee.spigot.api.MainSpectatorInventory;
import com.janboerman.invsee.spigot.api.response.*;

public void createSpectatorInventory(InvseeAPI api, String targetPlayerName) {
    CompletableFuture<SpectateResponse<MainSpectatorInventory>> future = api.mainSpectatorInventory(targetPlayerName);
    future.whenComplete((response, error) -> {
        // The future completes in the server's primary thread, so it's safe to use Bukkit API methods.

        // Check whether an inventory could be created successfully:
        if (error == null) {
            if (response.isSuccess()) {
                // Success!
                MainSpectatorInventory spectatorInventory = response.getInventory();

                // Now do whatever you want! :)

            } else {
                // The spectator inventory could not be created - this has a reason:
                NotCreatedReason reason = response.getReason();
                // Might want to use this reason in your diagnostics, e.g. customise a reply to a CommandSender, or log it.
            }
        } else {
            // A Java exception occurred when trying to create the inventory. An example for how to handle it:
            myPlugin.getLogger().log(Level.SEVERE, "Error when creating spectator inventory for: " + targetPlayerName, error);
        }
    }
}
```

Let's go over some of the types now. The API method `mainSpectatorInventory` returns a CompletableFuture<SpectateResponse<MainSpectatorInventory>>. It returns a CompletableFuture because the API may need to perform some costly IO operations such as fetching the target's UUID from a Mojang. This is too heavy to do on the server's primary thread.

Next up the `SpectateResponse` is a [sum type](https://en.wikipedia.org/wiki/Tagged_union) of two cases:
1. The inventory could be created successfully, in which case `response.isSuccess()` returns true and it is safe to call `response.getInventory()`.
2. The inventory could not be created, in which case `response.isSuccess()` return false and it is safe to call `response.getReason()`.

You can think of SpectateResponse<T> as similar to java.util.Optional<T>, but with some additional information, should the optional be empty (the NotCreatedReason). Functional programmers may also recognise `SpectateResponse<MainSpectatorInventory>` as `Either<NotCreatedReason, MainSpectatorInventory>`.
