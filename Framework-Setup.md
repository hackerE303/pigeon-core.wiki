# Framework Setup

To begin using Pigeon Core, you must bootstrap the framework inside your main mod class during the early initialization phase. Pigeon Core hooks into the Forge Mod Event Bus to automate registrations and coordinate cross-mod compatibility mechanisms smoothly.

No extra custom class annotations are required; you only need to invoke the initialization method inside your mod's main constructor.

---

## Basic Initialization

The quickest way to start is by passing the Forge Mod Event Bus, a `null` configuration parameter (which applies the default framework behaviors), and your unique `MODID`.

Here is a standard implementation example:

```java
package com.examplemod;

import net.minecraftforge.common.MinecraftForge;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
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