## How to create a AirDrop?

An AirDrop is basically a chest which will fall from the sky, containing some items.

To create one, you need a location which will mark the center of a circle with the given radius. You can alternatively add the dropped Items.
```java
new AirDrop(new Location(Bukkit.getWorld("world"), 100, 100, 100), 5)
```

If you want to add some items afterwards, you can do so by using the `addDrops()` method inside the "_AirDrop _" class.
If you want to remove some items afterwards, you can do so by using the `removeDrops()` method or the `setDrops()` method inside the "_AirDrop _" class.

The AirDrop will only be spawned if you run the `spawn()` method.
