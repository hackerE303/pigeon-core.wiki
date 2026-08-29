Pigeon Core is built from the ground up to support a unified, interconnected ecosystem where different mods using the framework can securely interact and communicate. By treating the registry system like an accessible centralized map, any mod can safely query or hook into elements registered by peer mods, facilitating smooth cross-mod integrations.
To manage this safely, all elements provided by Pigeon Core expose two critical identification methods: `pigeid()` and `modid()`. Overriding these methods allows developers to fine-tune how their custom elements are recognized by the framework's runtime engines.

## Identification Methods

When extending an element provided by Pigeon Core you have direct access to these lifecycle hooks.

> ⚠️ **Lifecycle Behavior:** These methods are executed during object construction to initialize the base class's internal `final` fields. Because these values are assigned directly to `final` variables at instantiation time, the strings returned by your overrides are locked in permanently for that instance and cannot be dynamically changed later at runtime.

`pigeid()`

- **Purpose:** Defines the specific registry name for your element.
- **Behavior:** By default, returns the `@AutoRegister` content. Override allows you to change the `@AutoRegister` content.

`modid()`

- **Purpose:** Defines the specific mod id for your element.
- **Behavior:** By default, returns your MODID. Override signals that you are going to use resources from another mod.

## Example

Here is a practical example of an addon creating an item designed to bridge resources with another mod:

```java
package com.exampleaddon.item;

import software.hacker_E303.pigeon_core.item.EItem;
import software.hacker_E303.pigeon_core.main.AutoRegister;

@AutoRegister("alloy_casing")
public class ModExtensionItem extends EItem {

    /*
     * Overriding pigeid changes the internal registry key name.
     * The item will register as 'industrial_mod:advanced_alloy_casing'.
     */
    @Override
    public String pigeid() {
        return "advanced_alloy_casing";
    }

    /*
     * Overriding modid instructs automatic runtime systems to look
     * inside a parent mod's workspace for assets.
     */
    @Override
    public String modid() {
        return "industrial_mod";
    }
    // Now getTextureLocation() returns 'industrial_mod:textures/items/advanced_alloy_casing.png'
}
```

## Shared Registries

Instead of writing complex reflection code, you simply call the provided core methods to securely interface with another mod.
Config-files are also managed by Pigeon Core, so your mod can dynamically check the configuration settings of a companion mod runtime.
