## First Step

Add the dependency to your build.gradle:

```
repositories {
    maven {
        url = "https://maven.pkg.github.com/hackerE303/pigeon-core"
        credentials {
            username = System.getenv("GITHUB_USERNAME")
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    api 'software.hacker_E303:pigeon_core:1.0.0-forge-1.20.1'
}

```
Add the dependency to your mod.toml file:

```
[[dependencies.example_mod]] 
    modId="pigeon_core"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="AFTER"
    side="BOTH"
```

Then, to begin using Pigeon Core, you must bootstrap the framework inside your main mod class during the early initialization phase. Pigeon Core hooks into the Forge Mod Event Bus to automate registrations and coordinate cross-mod compatibility.

## Example

No extra annotations are required; you only need to invoke the initialization method inside your mod's main constructor.
This takes the IEventBus, Settings class, and String as parameters. Here is a standard implementation example:

```java
package com.examplemod;

import software.hacker_E303.pigeon_core.PigeonCore;

@Mod(ExampleMod.MODID)
public class ExampleMod {
    public static final String MODID = "examplemod";

    public ExampleMod() {
        // Register the mod instance to the Minecraft Forge event bus
        MinecraftForge.EVENT_BUS.register(this);
        
        // Retrieve the Mod Event Bus from Forge
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();

        // Bootstrapping Pigeon Core with default settings (null)
        PigeonCore.init(bus, null, MODID);
    }
}
```

## Custom Settings

Pigeon Core features an abstract `Settings` architecture that allows you to finely tune framework features, module configurations, and mechanics for your mod. When you pass a custom configuration instead of `null`, you must extend the `Settings` class and override its four core abstract sub-providers:
* `pigeItemServer()` — Manages internal canned item properties.
* `turretServer()` — Configures registry keys for turret ammunition, fuel, and upgrades.
* `gunClient()` — Controls client-side weapon behavior (e.g., overlay visibility and audio feedback).
* `gunServer()` — Enforces server-side physics and integrity validation (e.g., item durability and player recoil vectors).

```java
package com.examplemod.common;

import software.hacker_E303.pigeon_core.common.Settings;

public class ExampleModSettings extends Settings {

    @Override
    protected PigeItemServer pigeItemServer() {
        return new PigeItemServer() {
            @Override
            public String emptyCanItem() {
                return "aluminum_can"; // Overrides the default "~none"
            }
        };
    }

    @Override
    protected TurretServer turretServer() {
        return new TurretServer() {
            @Override
            public String fuelItem() {
                return "pigeon_fuel_cell";
            }
            
            @Override
            public String magazineItem() {
                return "drum_magazine";
            }
            // Other turret items remain "~none" by default
        };
    }

    @Override
    protected GunClient gunClient() {
        return new GunClient() {
            @Override
            public boolean animationNoise() {
                return false; // Disables the holding noise
            }
        };
    }

    @Override
    protected GunServer gunServer() {
        return new GunServer() {
            @Override
            public boolean durability() {
                return true; // Enables weapon durability loss on the server
            }
            
            @Override
            public boolean pushPlayer() {
                return true; // Enables recoil pushback physics
            }
        };
    }
}
```

## Resource Directory Structure

To ensure that Pigeon Core can properly locate and load your mod's assets (textures, sounds, models, and animations), you must structure your `resources` folder (`src/main/resources/assets/<modid>/`) according to the framework's internal locator system defined in the `Path` utility:

```text
src/main/resources/assets/<modid>/
├── animations/
│   ├── entities/        # *.animation.json
│   ├── guns/            # *.animation.json
│   └── vehicles/        # *.animation.json
├── geo/
│   ├── entities/        # *.geo.json
│   ├── guns/            # *.geo.json
│   └── vehicles/        # *.geo.json
├── models/
│   ├── block/           # *.json
│   ├── guis/            # *.json
│   └── items/           # *.json
├── sounds/
│   ├── guns/            # *.ogg
│   ├── misc/            # *.ogg
│   └── turrets/         # *.ogg
└── textures/
    ├── blocks/          # *.png
    ├── entities/        # texture_*.png (requires 'texture_' prefix)
    ├── guns/            # texture_*.png (requires 'texture_' prefix)
    ├── guis/            # *.png
    ├── items/           # *.png
    ├── misc/            # *.png
    ├── particles/       # *.png
    ├── turrets/         # *.png
    └── vehicles/        # *.png
