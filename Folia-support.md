Edit 2023/08/31: There is a [known game-breaking bug](https://github.com/PaperMC/Folia/issues/144) with InvSee++ on Folia; use in production is strongly disrecommended until fixed. For this reason Folia support has been disabled since version 0.24.0.

Below you can read the old wiki article:

Since version 0.20.0, InvSee++ experimentally supports the [Folia](https://papermc.io/software/folia) server software. This server software throws away many of the implicit assumptions that Bukkit plugins could make because there was only a single main thread that ticked everything in the Minecraft world.

Folia changes this around by introducing multiple region schedulers, explained [here](https://docs.papermc.io/folia/reference/region-logic).
To accommodate for this change, InvSee++ introduced its own [Scheduler](https://jannyboy11.github.io/InvSee-plus-plus/javadoc/com/janboerman/invsee/spigot/api/Scheduler.html) abstraction, obtainable via [`InvseeAPI#getScheduler()`](https://jannyboy11.github.io/InvSee-plus-plus/javadoc/com/janboerman/invsee/spigot/api/InvseeAPI.html#getScheduler()). There are two implementations, the FoliaScheduler that is created when InvSee++ is running on Folia, and there is the DefaultScheduler that is a BukkitScheduler-based fallback implementation.

When InvSee++ is running on Folia, all CompletableFuture's returned by InvSee++ for spectating a specific target's inventory or enderchest, this CompletableFuture will complete in a task scheduled by the target's own entity scheduler. If the target is offline, then the CompletableFuture will complete in a task scheduled by the GlobalRegionScheduler. This makes it safe to make modifications to the SpectatorInventory.
