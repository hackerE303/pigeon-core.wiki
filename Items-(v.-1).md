`EItem` extends the vanilla `Item` class to streamline constructor boilerplates, providing lot of item events. You do not need to create manual `.json` files to define the item's texture and model definitions anymore, becouse framework directly links the texture and model to the specified `pigeid` and `modid` *(see [Cross Mod Compatibility (v. 1)](Cross-Mod-Compatibility))*:

```java
@Override
public String pigeid() {
    return "example_item";
}

@Override
public String modid() {
    return "example_mod";
}

// The texture and model name must be "example_item".
// These resources will be taken from the "example_mod" mod.

@Override
public Path getTexturePath(ItemStack stack) {
    return Path.TEXTURES.ITEM; // example_mod:textures/items/
}

@Override
public Path getModelPath(ItemStack stack) {
    return  Path.MODELS.ITEM; // example_mod:models/items/
}

// Model and texture will be taken from the specified path.
// If no custom 3D model is found,  will be used the vanilla 2D model.
```

## Features

* **Properties:** constructors automatically handle maximum stack sizes, food configurations, durability, and rarity formatting.
* **Encapsulated Interaction:** Simplifies vanilla's `InteractionResultHolder` logic into a readable `Interaction` enum.
* **Consumable Automation:** Direct overrides to apply potion effects upon eating and handle the inventory replacement.
* **Automated Tooltips:** Standardized translation key generation for localized hover text.

## Example

Here is an example demonstrating how to create a basic item, handle custom right-click actions, and format tooltips:

```java
package com.examplemod.item;

import software.hacker_E303.pigeon_core.item.EItem;
import software.hacker_E303.pigeon_core.main.AutoRegister;

@AutoRegister("example_item")
public class ExampleItem extends EItem {

    // Default constructor (standard 64 stack size)
    public ExampleItem() {
        super();
    }

    // Constructor with maximum stack size limits
    public ExampleItem(int maxStackSize) {
        super(maxStackSize);
    }

    // Constructor for durable/damageable tools or armor pieces
    public ExampleItem(Rarity rarity, int durability) {
        super(rarity, durability);
    }

    /**
     * Handles custom right-click actions using a simplified enum wrapper.
     */
    @Override
    public Interaction useEvent(ItemStack stack, Level level, Player player) {
        // Interaction can be SUCCESS, FAIL, or DEFAULT
        return Interaction.DEFAULT;
    }

    /**
     * Appends localized or dynamic hover text to the item stack.
     */
    @Override
    public void addTooltip(ItemStack stack, List<Component> tooltip) {
        // Automatically references translation key: "item.modid.pigeid.tooltip0"
        tooltip.add(this.getTooltipLine(0)); 
    }
}
```

## Food & Consumption

When an `EItem` is initialized using the `FoodProperties` constructor, the framework automatically hooks into the eating lifecycle.
If your consumable item should return a leftover item or an empty container to the player's inventory upon completion (e.g., eating a soup yields an empty wooden bowl), implement `IEatResult` on your item class:

```java
package com.examplemod.item;

import software.hacker_E303.pigeon_core.main.AutoRegister;

import software.hacker_E303.pigeon_core.item.EItem;
import software.hacker_E303.pigeon_core.item.common.IEatResult;

@AutoRegister("custom_soup")
public class CustomSoupItem extends EItem implements IEatResult {

    // Parameters: vanilla FoodProperties instance, animation use duration ticks
    public ExampleItem(FoodProperties foodProperties, int useDuration) {
        super(foodProperties, useDuration);
    }

    /**
     * Applies active potion effects to the consumer upon successful ingestion.
     */
    @Override
    public Effect whenEaten() {
        return null; 
    }

    /**
     * Method derived from the IEatResult interface (optional).
     */
    @Override
    public Item getResult() {
        return Items.BOWL; // The item placed into the player's inventory after eating
    }
}
```
*Note: The framework automatically skips this item generation logic if the player is currently in Creative Mode. If the user's inventory layout is completely full, the remnant item will be physically dropped onto the ground instead.*
