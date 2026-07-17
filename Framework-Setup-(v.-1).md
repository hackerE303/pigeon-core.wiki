To begin using Pigeon Core, you must bootstrap the framework inside your main mod class during the early initialization phase. Pigeon Core hooks into the Forge Mod Event Bus to automate registrations and coordinate cross-mod compatibility mechanisms smoothly.

## First Step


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

        // Bootstrapping Pigeon Core with default configuration (null)
        PigeonCore.init(bus, null, MODID);
    }
}
```

## 🛠️ Advanced Configuration: Custom Settings

Pigeon Core features an abstract `Settings` architecture (`software.hacker_E303.pigeon_core.common.Settings`) that allows you to finely tune framework features, module configurations, and mechanics for your mod.

When you pass a custom configuration instead of `null`, you must extend the `Settings` class and override its four core abstract sub-providers:
* `pigeItemServer()` — Manages internal canned item properties.
* `turretServer()` — Configures registry keys for turret ammunition, fuel, and upgrades.
* `gunClient()` — Controls client-side weapon behavior (e.g., overlay visibility and audio feedback).
* `gunServer()` — Enforces server-side physics and integrity validation (e.g., item durability and player recoil vectors).

### 1. Creating a Custom Settings Implementation

To customize behaviors, create a class extending `Settings` and override the specific nested server/client methods you want to change:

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
                return false; // Disables screen/animation noise on the client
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