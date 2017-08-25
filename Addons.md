## How to add addons?

To load your addons, you will have to put them inside the plugins/AlphaLibary/addons folder. This folder will only load addons and will not load spigot plugins! If not configured other way, the files of an addon will also be created inside this folder.

## How to create addons?

The steps of creating an addon is similar to the steps of creating a spigot plugin. First you have to create a main class which should extend "_Addon_".
```java
public class TestAddon extends Addon {

}
```
You can now easily acces the same methods as if it is a JavaPlugin.

After this creation, you will need to create a "_addon.yml_" where your plugin.yml is created in other cases.
Inside this "_addon.yml_" you should specify a name, a author, a version, a description and a main class.
```yml
name: TestAddon
author: AlphaHelix
version: 1.0
description: Shows the way of create a Addon
main: de.alphahelix.testaddon.TestAddon
```

## How to manage variables?

In the case you want Addon "_A_" to retrieve a variable from Addon "_B_". You can't use dependencies. You have to use the "_CrossSystemManager_".

In Addon "_B_" it should look like this:
```java
CrossSystemManager.addVar(new CrossSystemVariable() {
    @Override
    public String value() {
        return JSONUtil.toJson("Some object you want to convert");
    }

    @Override
    public String name() {
        return "my var name";
    }
});
```

And in Addon "_A_" you can now retrieve the value like this:
```java
if (CrossSystemManager.hasVar("my var name")) {
     String variableFromB = JSONUtil.getValue(CrossSystemManager.getVar("my var name"), String.class);
}
```


