### Using in Spigot/Paper Minecraft plugin

In spigot (and in it's forks) you must register new commands and events, by using the Main class of the plugin (the one that extends "JavaPlugin"), so instead of doing it like this:

```java
new WarpRemove(this);
new WarpCreate(this);
new Warp(this);
 
getServer().getPluginManager().registerEvents(new onPlayerChat(this), this);
getServer().getPluginManager().registerEvents(new onEnderman(this), this);
getServer().getPluginManager().registerEvents(new InventoryClose(this), this);
```

and then in for example in commands:

```java
public WarpCreate(Main m) {
    m.getCommand("createwarp").setExecutor(this);
    m.getCommand("createwarp").setTabCompleter(this);
}
```

To avoid the need of listing each one in Main class, you can just do this:

### Main class
```java
new AutomaticInitializer.Builder()
        .setPackageName("dev.tulis")
        .addInitVariable(Main.class, this)
        .run();
```

### Events:
```java
@Init
public class onPlayerJoin implements Listener {

    Main plugin;

    public onPlayerJoin(Main m) {
        m.getServer().getPluginManager().registerEvents(this, m); // This line is extremely important!
        plugin = m;
    }

    @EventHandler
    public void onPlayerJoinEvent(PlayerJoinEvent e) {
        Player p = e.getPlayer();
        // Your handler logic
    }
}
```

### Commands:
```java
@Init
public class Stats implements CommandExecutor {

    Main plugin;

    public Stats(Main m) {
        m.getCommand("stats").setExecutor(this); // This line is extremely important!
        plugin = m;
    }

    @Override
    public boolean onCommand(@NotNull CommandSender sender, @NotNull Command cmd, @NotNull String arg2, @NotNull String[] args) {
        // Your command logic

        return true;
    }
}
```

And just like that, we removed all of "new (...)" from your Main file! 