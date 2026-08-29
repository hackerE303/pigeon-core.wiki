`PigeGui` is the base class for all auto-registered graphical interfaces in Pigeon Core. It handles the entire lifecycle of a GUI, from registration and rendering to input handling and external slot access. You do not need to manually register `MenuType` entries or write network boilerplate. The framework centralizes everything through `AutoRegister` and dispatches the correct render path.

Every GUI class must be annotated with `@AutoRegister("gui_id")`. The framework automatically discovers the class, instantiates it, and populates the internal registry. Once registered, you can retrieve the GUI instance anywhere in your code without keeping static references.
After registration, access the GUI through its class or its combined mod identifier:

```java
// Get by class
ExampleGui gui = PigeGui.get(ExampleGui.class);

// Get by string identifier
PigeGui gui = PigeGui.getById("modid", "example_gui");

// The registry is populated at startup.
// All instances are singletons managed by the framework.
```

## Example

Here is an example demonstrating the minimum implementation requirements for a GUI:

```java
package com.examplemod.gui;

import software.hacker_E303.pigeon_core.main.AutoRegister;

import software.hacker_E303.pigeon_core.common.PigeGui;
import software.hacker_E303.pigeon_core.common.gui.GuiContext;

@AutoRegister("example_gui")
public class ExampleGui extends PigeGui {

    @Override
    public void renderInterface(GuiContext ctx, Player player) {
        ctx.renderText("gui.examplemod.example_gui.title", null, () -> true);
    }
}
```

## General

The visual frame of the GUI is controlled through `getBackground()`. By default, the framework searches for the texture named as your GUI inside the `Path.TEXTURE.GUI` path. Override this method to disable the background or to provide custom bounds.

```java
@Override
public Background getBackground(LayoutBounds bounds) {
    return Background.create(bounds, false); // No background texture
}
```

The `LayoutBounds` parameter defines the rectangular area and the position of the GUI. You can also override `getInventoryPosition()` to reposition the player's inventory section when `hasReceiverInventory()` is enabled.

Several flags control how the GUI interacts with the player and the world. These are checked before and during rendering.
`hasReceiverInventory()` determines whether the player's own inventory is drawn at the bottom of the screen.

```java
@Override
public boolean hasReceiverInventory() {
    return true;
}
```

`hasSenderInventory()` enables persistent storage for the custom slots. When active, items placed in the GUI are saved to the source entity's NBT or to the source item's tag, surviving server restarts. When disabled, slots are ephemeral and lost on close.

```java
@Override
public boolean hasSenderInventory() {
    return true;
}
```

`shouldPauseGame()` controls whether single-player time freezes while the GUI is open. This is useful for configuration screens.

```java
@Override
public boolean shouldPauseGame() {
    return true;
}
```

`getButtonSound()` returns the sound played when buttons are pressed. By default, it uses the framework's internal button click.

## Render

The framework dispatches to exactly one `renderInterface()` overload based on the source of the GUI opening. You must override the variant that matches your use case. The first parameter is always the `GuiContext`, which accumulates all visual elements. The second parameter is always the `Player` receiving the GUI. The third parameter, when present, is the sender: the entity, block position, or item stack that triggered the opening.

**Player source.** Used when the GUI is opened directly on the player without any external context.

```java
@Override
public void renderInterface(GuiContext ctx, Player player) {
    ctx.renderText("gui.examplemod.title", null, () -> true);
}
```

**Entity source.** The sender entity is provided as the third parameter. Use this for GUIs opened by right-clicking an entity.

```java
@Override
public void renderInterface(GuiContext ctx, Player player, Entity sender) {
    ctx.renderText("gui.examplemod.entity_title", null, () -> true);
}
```

**Block source.** The block position is provided as three coordinates. Use this for GUIs opened by interacting with a block.

```java
@Override
public void renderInterface(GuiContext ctx, Player player, double x, double y, double z) {
    ctx.renderText("gui.examplemod.block_title", null, () -> true);
}
```

**Item source.** The item stack is provided as the third parameter. Use this for GUIs opened by using an item. 

```java
@Override
public void renderInterface(GuiContext ctx, Player player, ItemStack sender) {
    ctx.renderText("gui.examplemod.item_title", null, () -> true);
}
```

## Input

The framework intercepts keyboard events and routes them through three lifecycle methods. All run on the client unless one.

This method triggers on the client side whenever the player presses any keyboard key while the interface is active. Returning `true` allows Minecraft to perform its default system handling for that key. Returning `false` consumes the event entirely, which blocks subsequent engine actions; such as preventing the Escape key from closing the current GUI.

```java
@Override
public boolean onKeyPressed(int keyCode, int scanCode, int modifiers) {
    return true;
}
```

This method executes on the client side when the player inputs a printable character that produces a text symbol. Returning `false` intercepts and captures the typed character, preventing default text field updates and automatically forwarding the input data directly to the server side via the `handleCharInput()` architecture.

```java
@Override
public boolean onCharTyped(char c) {
    return true;
}
```

This method runs exclusively on the logical server to process inputs forwarded from a connected client. When handling text input, `c` carries the character data. For functional, non-printable key presses, `c` defaults to `(char) 0`, and the specific input must be evaluated using the native GLFW key identifier stored inside `keyCode`.

```java
@Override
public void handleCharInput(char c, int keyCode, Entity sender, Player player) {
    // Process server-side input
}
```

# Elements

The `GuiContext` class is the builder for the visual interface. Inside any `renderInterface()` overload, you populate the context with elements. The framework handles rendering and networking automatically. All methods accept an optional `LayoutBounds` for positioning and a `BooleanSupplier` for visibility.

```java
/**
 * Draws a static texture or sprite at the specified location bounds.
 */
ctx.renderImage(Location.create(Path.TEXTURE.GUIS, "image"), bounds, () -> true);

/**
 * Displays a translatable localization key string automatically resolved by the client language files.
 */
ctx.renderText("gui.examplemod.label", bounds, () -> true);

/**
 * Displays a raw, literal string onto the screen without looking up any translation keys.
 */
ctx.renderLiteralText("Raw text", bounds, () -> true);

/**
 * Shows a localized text label that dynamically reveals a descriptive tooltip box when hovered by the mouse.
 */
ctx.renderInfo("gui.label", "gui.tooltip", bounds, () -> true);

/**
 * Defines a standalone, invisible bounding region that shows a localized tooltip when hovered by the mouse.
 */
ctx.renderTooltip("gui.hint", bounds, () -> true);

/**
 * Creates a clickable button whose action callback runs on the logical server. 
 * If a texture named "[texture_name]_enabled" exists in the same path, the framework 
 * automatically displays it when the mouse hovers over the button.
 */
ctx.renderButton("gui.button", Location.create(Path.TEXTURE.GUIS, "button"), bounds, action -> {
    // Server-side click handler logic goes here
}, () -> true);

/**
 * Adds a functional inventory slot tied to the network container,
 * complete with optional insertion and extraction item filters.
 */
ctx.renderSlot(0, bounds,
    stack -> stack.is(Items.DIAMOND), // Insertion condition filter
    stack -> true, // Extraction condition filter
    () -> true); // Visibility condition supplier

/**
 * Embeds a fully rendered, rotating 3D entity preview widget directly into the GUI layout boundaries.
 */
ctx.renderEntity(targetEntity, bounds, display -> {
    // Custom display or rotation configuration goes here
}, () -> true);

/**
 * Embeds a static 2D item icon display widget based on the provided ItemStack properties.
 */
ctx.renderItemDisplay(itemStack, bounds, display -> {
    // Custom display overlay or enchantment glint configuration goes here
}, () -> true);
```

# Opening

GUIs are opened from the sender's perspective. The first argument is always the player receiving the interface. The second argument, when present, is the sender triggering the opening. 
The framework handles all network synchronization. The correct `renderInterface()` overload is invoked automatically based on the opening method used.

```java
// Examples of opening a registered PigeGui instance from different sources:

/**
 * Opens the GUI directly for the player without any external physical context.
 */
PigeGui.get(ExampleGui.class).open(player);

/**
 * Opens the GUI using an Entity context (e.g., right-clicking a custom mob).
 */
PigeGui.get(ExampleGui.class).open(player, entity);

/**
 * Opens the GUI using specific Block coordinates (e.g., interacting with a block).
 */
PigeGui.get(ExampleGui.class).open(player, x, y, z);

/**
 * Opens the GUI using the ItemStack currently held in the player's main hand.
 */
PigeGui.get(ExampleGui.class).open(player, itemStack);

/**
 * Opens the GUI using the ItemStack held in a specific hand (MAIN_HAND or OFF_HAND).
 */
PigeGui.get(ExampleGui.class).open(player, itemStack, InteractionHand.OFF_HAND);
```

# External Access

The `InteractionContext` allows reading and writing slot contents from outside the GUI session. Obtain it through one of the `interact()` overloads on the GUI instance. If the GUI is currently open, the live container is modified directly. If closed, the framework reads from or writes to the underlying persistent storage when available.

```java
// Target the open GUI for a specific player
PigeGui.get(ExampleGui.class).interact(player).setItem(stack, 0);

// Target the slots backed by an entity
PigeGui.get(ExampleGui.class).interact(entity).getItem(0);

// Target the slots stored inside an item
PigeGui.get(ExampleGui.class).interact(itemStack).removeItem(0, 64);
```

`setItem()` places a stack into a slot, replacing any existing content. `addItem()` merges the stack with existing content if the item type matches. `getItem()` returns the stack at the given index. `removeItem()` extracts up to the requested count and returns the removed stack.
Entity-backed and item-backed contexts persist through world restarts when `hasSenderInventory()` is enabled. Player and block contexts only work while the GUI is actively open.

