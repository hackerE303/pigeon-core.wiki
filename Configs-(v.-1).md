Pigeon Core features a powerful, tree-structured configuration framework that allows you to easily create and manage deeply nested server configs with built-in type safety, default values, and range boundaries.

## Features
* **Tree Layout:** Use folders to logically organize options (e.g., `machinery -> steam_boiler -> max_pressure`).
* **Type Safety:** Enforce data types explicitly using standard Java classes (e.g., `Integer.class`, `Double.class`).
* **Range Bounds:** Automatically constraints numeric properties with a predefined minimum and maximum threshold.

## Example
Here is a full implementation example demonstrating nested folders, integers, and decimals with variable bounds:

```java
package net.examplemod.steamsteel.init;

import software.hacker_E303.pigeon_core.main.AutoRegister;

import software.hacker_E303.pigeon_core.common.PigeConfig;
import software.hacker_E303.pigeon_core.common.config.ConfigContext;

@AutoRegister("steam_steel_config")
public class SteamSteelConfig extends PigeConfig {

    @Override
    public void build(ConfigContext ctx) {
        // Defines server-side execution context properties
        ctx.server(server -> {

            // 'machinery' Category Folder
            server.folder("machinery", machinery -> {

                machinery.folder("steam_boiler", boiler -> {
                    // Structure: key, type, default, min, max
                    boiler.add("max_pressure", Integer.class, 250, 50, 1000);
                    boiler.add("water_consumption_rate", Double.class, 1.5, 0.1, 5.0);
                });

                machinery.folder("auto_miner", miner -> {
                    miner.add("energy_per_tick", Integer.class, 40, 10, 200);
                    miner.add("operation_delay", Integer.class, 100, 20, 600);
                });
            });

            // 'world_gen' Category Folder
            server.folder("world_gen", worldGen -> {

                worldGen.folder("copper_ore", copper -> {
                    copper.add("vein_size", Integer.class, 8, 1, 32);
                    copper.add("min_height", Integer.class, -16, -64, 320);
                    copper.add("max_height", Integer.class, 112, -64, 320);
                });

                worldGen.folder("oil_springs", oil -> {
                    oil.add("spawn_chance_per_chunk", Double.class, 0.02, 0.0, 1.0);
                });
            });
        });
    }
}
```

* `ctx.server(FolderContext builder)`:
Specifies properties that run on the physical or integrated server loop. 

* `ctx.client(FolderContext builder)`:
Specifies properties that run on the physical or integrated client loop. 

* `ctx.common(FolderContext builder)`:
Specifies properties that run on the both sides. 

* `folder(String name, FolderContext subFolder)`:
Creates an interior layer in the config layout tree.

* `add(String key, Class<T> type, T defaultValue, T min, T max)`:
Appends a variable to the active configuration path.

1. `key`: The parameter label string (this is taken from your lang file as config.<modid>.<pigeid>.<key>).
2. `type`: `Integer.class`, `Double.class`, `Float.class`, `Boolean.class`, `String.class`, `List.class` or `Item.class`.
3. `defaultValue`: The base value of your config option. If it's a number, it must stay between the `min` / `max` range.
4. `min` / `max`: Clamps values to legal thresholds (works only with numeric types).

## How to get a value
To retrieve a registered configuration value at runtime anywhere in your mod's code, follow the example below:

```java
import software.hacker_E303.pigeon_core.PigeonCore;

// Fetching properties from the file structure example
int maxPressure = PigeonCore.getConfig("steam_steel", "steam_steel_config")
    .get("machinery.steam_boiler.max_pressure", Integer.class);
```
