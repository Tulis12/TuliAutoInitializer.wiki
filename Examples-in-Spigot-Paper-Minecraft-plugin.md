### Main class
```java
new AutomaticInitializer.Builder()
        .setPackageName("dev.tulis")
        .addInitVariable(Main.class, this)
        .run();
```

### Events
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

### Commands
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

And just like that, we removed all of "new (...)" from your Main class file! 