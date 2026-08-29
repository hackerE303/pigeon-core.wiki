The `EResources` abstract class is the centralized data registry engine of Pigeon Core. Built around the framework's "Single Init" architectural philosophy, it completely eliminates the traditional boilerplate associated with Forge modding. 

Instead of scattering `@Mod.EventBusSubscriber` classes, `RegisterEvent` listeners, and `EntityAttributeCreationEvent` hooks across multiple packages, developers can consolidate their entire registry footprint into a single, cohesive file. Furthermore, *it requires no `@AutoRegister` annotations*, becouse Pigeon Core automatically detects any class extending `EResources` and bootstraps it during the initialization phase. 

## Tabs

The `TabContext` is not restricted to Minecraft's creative inventory. It also acts as a structural indexer:
* **Abstract Grouping:** Calling `Tab.create("tab_id", ...)` registers a collection under a custom ID. This grouping can be queried at runtime to populate modular custom GUIs (shop inventories, or upgrade panels) without hardcoding lists.
* **Creative Grouping:** Appending `.isCreative("icon_element_id")` tells Pigeon Core to additionally expose this registry collection to the vanilla Creative Inventory, using the specified element as the visual icon.

## Sounds

The `SoundContext` maps raw string keys to the game's audio engine without requiring you to manually instantiate standalone SoundEvent objects or register them across multiple files. It handles both individual lookups and high-density audio profiles:

* **Single Events:** `Location.create(path, "id")` registers a discrete sound event bound to a specified root sub-folder path.
* **Batch Registration:** `MultiLocation.create(path, "id1", "id2", ...)` simplifies structural registration by batching a collection of string keys under the same sub-path in a single line, reducing the code footprint.

## Entity Stats

The `EntityStatsContext` uses a fluent data builder (`InitStats`) to define structural and physical characteristics for your mod's elements. Rather than scattering values across entity class overrides and Forge attribute initialization events, these baselines are bound directly to the element's registry ID string:

* **Selectors:** Calling foundational methods like `.entity()`, `.living()`, or `.mob()` directly after `InitStats.create("id")` routes you to a specialized builder. This ensures you are only exposed to the appropriate configuration methods.
* **Stats:** Fluid methods like `.health(value)`, `.speed(value)`, and `.damage(value)` explicitly configure base survival and combat stats, cleanly overriding the framework's smart defaults without needing boilerplate `AttributeSupplier` code.
* **Dimensions:** `.boundingBox(width, height, scale, shadow)` completely automates hitbox allocation and client-side rendering shadow size, removing the need to hardcode `EntityDimensions` inside the entity class.
## Entity Spawns

The `EntitySpawnsContext` intercepts the natural world generation pipeline via `SpawnPlace`, allowing you to inject entity distribution rules across the dimension layer without writing JSON structure modifications or listening to low-level world events:

* **Biome:** `SpawnDefinition.create("biome name")` references singular biomes.
* **Biome Tag:** Passing a biome tag identifier prefixed with a `#` symbol references a biome tag.
* **Modifiers:** Methods like `.min()`, `.max()`, and `.weight()` control group sizes and spawn density.

## Attributes

The `AttributeContext` handles the programmatic creation of custom RangedAttribute entries.

Calling `ctx.add("attribute_id", defaultValue, minValue, maxValue)` completely automates the traditional registration lifecycle. Under the hood, Pigeon Core instantiates the underlying attribute object, registers it to the global system.

## Example

Below is a clean implementation showcasing how to register resources using standard framework utilities:

```java
package com.examplemod.main;

import software.hacker_E303.pigeon_core.util.locator.Path;
import software.hacker_E303.pigeon_core.util.locator.Location;
import software.hacker_E303.pigeon_core.util.locator.MultiLocation;

import software.hacker_E303.pigeon_core.common.Tab;
import software.hacker_E303.pigeon_core.main.EResources;

import software.hacker_E303.pigeon_core.entity.common.stats.InitStats;
import software.hacker_E303.pigeon_core.entity.common.spawn.SpawnPlace;
import software.hacker_E303.pigeon_core.entity.common.spawn.SpawnDefinition;

public class ModResources extends EResources {

    @Override
    protected void registerTabs(TabContext ctx) {
        
        // Abstract grouping for a custom GUI interface
        ctx.add(Tab.create("hardware_upgrades", "nanite_matrix", "thermal_vent"));

        // Grouping that is additionally exposed to the vanilla Creative Inventory
        ctx.add(Tab.create("example_tab", "test_item", "defense_drone").isCreative("test_item"));
    }

    @Override
    protected void registerSounds(SoundContext ctx) {
        
        // Example 1: Registering a single sound event using Location
        ctx.add(Location.create(Path.SOUND.MISC, "hakuna_matata"));

        // Example 2: Batch registering multiple sound events using MultiLocation
        ctx.add(MultiLocation.create(Path.SOUND.TURRETS,
            "defense_drone.hurt", 
            "defense_drone.death",
            "defense_drone.ambient", 
            "defense_drone.scan")
        );
    }

    @Override
    protected void registerEntityStats(EntityStatsContext ctx) {
        
        // Binds physical attributes, max health, like the `createAttributes()` method
        ctx.add(InitStats.create("defense_drone").turret().health(35).shootRange(400)

            // Power Duration in ticks; bounding box parameters: width, height, scale, shadow size.
            .powerDuration(2400l).boundingBox(0.8, 0.8, 1.0, 0.4)
        );
    }

    @Override
    protected void registerEntitySpawns(EntitySpawnsContext ctx) {

        // Configures natural world generation and biome distribution rules for entities
        ctx.add(SpawnPlace.create("defense_drone").define(

            // Example 1: using directly a biome (minecraft or any pige mod biome).
            SpawnDefinition.create("plains").min(1).max(2).weight(5).category(MobCategory.MISC),

            // Example 2: using the biome tags (minecraft or any pige mod biome tag).
            SpawnDefinition.create("#minecraft:underground").min(6).max(7).weight(3)
        ));
    }

    @Override
    protected void registerAttributes(AttributeContext ctx) {
        
        // Registers a custom, network-synced attributes for living entities.
        ctx.add("pokemon_aura", 256.0, 0.0, 1000.0);
    }
}
```

The `@AutoRegister("id")` annotation is what seamlessly maps the physical code logic to the stats and spawn rules you defined in `EResources`.
Here is how the `defense_drone` from the example above would look in its actual class file:

```java
package com.examplemod.entity;

// The pigeid here MUST match the id used in InitStats.create() and SpawnPlace.create()
@AutoRegister("defense_drone")
public class DefenseDrone extends ETurret {
    ...
}
```

## Frequently Asked Questions

**Q: Do I need to initialize my `ModResources` class inside my main mod file constructor?**  
**A:** No. Pigeon Core uses high-performance scanning mechanisms to detect and bootstrap any class extending `EResources` automatically. You simply define the class, and the framework integrates it during the boot process.

**Q: Can I use `InitStats.create()` to modify vanilla Minecraft entities?**  
**A:** No, the `EntityStatsContext` is strictly designed to automate the registration pipeline for your mod's custom elements. For modifying vanilla entities, standard Forge event listeners or direct Mixin injections remain the appropriate approach.
