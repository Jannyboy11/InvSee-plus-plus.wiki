# Welcome to the InvSee-plus-plus wiki!

This is where you can find information on the InvSee++ API. This wiki contains code examples and how-tos.
Note that the API is licensed under the [LGPLv2.1](https://github.com/Jannyboy11/InvSee-plus-plus/blob/master/LICENSE.txt), meaning it is free to use, modify and distribute, but using the API from your own plugin does not require you to adopt the same license :)

## Getting your instance of the API

In your plugin.yml add InvSee++ to the list of dependencies:
```yml
depend:
  - InvSeePlusPlus
```

In your onEnable, obtain the InvSee++ plugin instance and get the API instance:
```java
package com.example;

import com.janboerman.invsee.spigot.InvseePlusPlus;
import com.janboerman.invsee.spigot.api.InvseeAPI;

import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        InvseePlusPlus invseePlusPlus = (InvseePlusPlus) getServer().getPluginManager().getPlugin("InvSeePlusPlus");
        InvseeAPI invseeApi = invseePlusPlus.getApi();

        //do more stuff: configuration, commands, event listeners, bukkit runnables, etc.
    }

}
```



