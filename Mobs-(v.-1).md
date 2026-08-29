Standard mobs in Pigeon Core bypass the traditional Forge registry boilerplate by extending a framework's `EMob` class.
You do not need to create manual `.json` files to define the item's texture and model definitions anymore, becouse framework directly links the texture and model to the specified `pigeid` and `modid` (see [Cross Mod Compatibility (v. 1)](Cross-Mod-Compatibility)):

```java
@Override
public String pigeid() {
    return "example_mob";
}

@Override
public String modid() {
    return "example_mod";
}

// The texture and model name must be "example_mob".
// This resource will be taken from the "example_mod" mod.

@Override
public Path getTexturePath() {
    return Path.TEXTURE.ENTITIES; // example_mod:textures/entities/
}

// The texture will be taken from the specified path.
```

Furthermore, because Pigeon Core manages the registry centrally, you can retrieve any registered entity at runtime without keeping static references by using `PigeonCore.getEntityType("modid", "pigeid")`.

# EMob

By extending `EMob`, you detach your entity's logic from the registration lifecycle. While `EResources` (the `EntityStatsContext` and `EntitySpawnsContext`) handles the definition of stats and spawns, `EMob` serves as the container for your specific class logic:
* **Management:** Eliminates the need for manual `AttributeSupplier` *(see [Resources (v. 1)](Resources))*.
* **AI Integration:** Exposes `addCustomGoals()` as a clean lifecycle hook for entity behavior.
* **Model Mapping:** Binds the entity to its visual java model via `getModelLayer()`.
* **Sound Mapping:** Provides a standardized `BehaviorSounds` implementation.

## Example

Here is a practical template demonstrating the minimum implementation requirements for an entity:

```java
package com.examplemod.entity;

import software.hacker_E303.pigeon_core.main.AutoRegister;
import software.hacker_E303.pigeon_core.entity.EMob;
import software.hacker_E303.pigeon_core.entity.common.IEntitySounds.BehaviorSounds;

@AutoRegister("test_mob")
public class TestMob extends EMob {

    public TestMob(EntityType<? extends EMob> mob, Level level) {
        super(mob, level);
    }
    
    /**
     * Defines the sound profile for this entity.
     * Order of parameters: ambient, death, hurt, step, volume, pitch
     */
    @Override
    public BehaviorSounds getSounds() {
        return BehaviorSounds.create(null, null, null, null, 0.0f, 0.0f);
    }

    /**
     * Injects custom AI goals.
     */
    @Override
    public void addCustomGoals() {
    }

    /**
     * Defines the visual model layer used by this entity.
     * By default, this returns the standard CharacterModel (player/villager).
     */
    @Override
    public ModelLayerLocation getModelLayer() {
        return CharacterModel.LAYER_LOCATION;
    }

}
```

`EMob` provides direct access to the entity's stats via the `getStats()` method, returning a `MobStats` object (extends `MutableStats`).
Changes made through `getStats()` are **local to that specific entity instance only**. They do not affect the global `EResources` definitions or other entities of the same type. These modifications are tracked per-instance and automatically persisted by the framework, ensuring that the specific mob retains its unique state after world restarts. Example below:

```java
// Only affects this specific mob instance
this.getStats().getBoudingBox().modify().setWidth(0.1f).setHeight(0.7f);
```

# AnimatableEMob

`AnimatableEMob` is the base class for entities requiring animations. It extends `EMob` and integrates with Pigeon Core's internal animation engine, which operates using standard Java models and logic.
It retains all `EMob` functionality, including `getStats()` for persistent data, default model mapping, and `addCustomGoals()` for AI behavior.

## Example

To enable animations, implement the `getAnims()` and `getAnimManagers()` methods as shown below:

```java
package com.examplemod.entity;

import software.hacker_E303.pigeon_core.main.AutoRegister;
import software.hacker_E303.pigeon_core.entity.animation.AnimatableEMob;

import com.examplemod.entity.animations.ExampleAnimations;

@AutoRegister("animated_mob")
public class AnimatedMob extends AnimatableEMob {

    public AnimatedMob(EntityType<? extends AnimatableEMob> mob, Level level) {
        super(mob, level);
    }

    /**
     * Defines the list of animations available for this entity.
     */
    @Override
    public Animations getAnimations() {
        return Animations.create(ExampleAnimations.HELLO, ExampleAnimations.WALK);
    }

    /**
     * Defines the animation managers, determining the priority and logic for playing animations.
     */
    @Override
    public AnimationManagers getAnimationManagers() {
        return AnimationManagers.create(AnimatedMob.class, 1);
    }
}
```

## AnimatableEMobModel

When creating a custom animated mob, the model must extend `AnimatableEMobModel`. This base class hooks your Java `ModelPart` hierarchy directly into the framework's internal animation engine.

```java
package com.examplemod.client.model;

import software.hacker_E303.pigeon_core.entity.animation.gear.AnimatableEMobModel;
import software.hacker_E303.pigeon_core.entity.animation.gear.AnimatableParts;

// No @AutoRegister needed for models
public class ExampleMobModel extends AnimatableEMobModel<YourAnimatedMob> {

    public static final ModelLayerLocation LAYER_LOCATION =
        new ModelLayerLocation(Location.create(Path.NONE, "example_mob").from("modid"), "main");

    // Define your custom model parts locally
    private final ModelPart exampleTorso;
    private final ModelPart exampleLeftLeg;
    private final ModelPart exampleRightLeg;

    private final AnimatableParts ANIMATABLE_PARTS;

    public ExampleMobModel(ModelPart root) {
        super(root);
        
        // Initialize your custom parts from the root node
        this.exampleTorso = root.getChild("example_torso");
        this.exampleLeftLeg = this.torso.getChild("example_left_leg");
        this.exampleRightLeg = this.torso.getChild("example_right_leg");

        // Register parts to expose them directly to the animation engine
        // The identifiers must exactly match the names of your bones in the animation data
        this.ANIMATABLE_PARTS = new AnimatableParts() 
            .register("Torso", this.exampleTorso)
            .register("LeftLeg", this.exampleLeftLeg)
            .register("RightLeg", this.exampleRightLeg);
    }

    @Override
    public AnimatableParts getAnimableParts() {
        return this.ANIMATABLE_PARTS;
    }

    // bodyParts() and createBodyLayer() follow standard vanilla/Forge practices...
}
```
# ETurret

`ETurret` extends `AnimatableEMob` and serves as the base abstraction for stationary or automated defensive structures. It introduces built-in mechanics for target acquisition, ammunition management, and fire-rate handling through dedicated lifestyle methods like `handleShoot()` and `getBullet()`.

## Example

Here is a practical template demonstrating the minimum implementation requirements for a turret entity:

```java
package com.examplemod.entity;

import software.hacker_E303.pigeon_core.entity.ETurret;
import software.hacker_E303.pigeon_core.entity.EBullet;
import software.hacker_E303.pigeon_core.main.AutoRegister;

@AutoRegister("example_turret")
public class ExampleTurret extends ETurret {

    public ExampleTurret(EntityType<? extends ETurret> turret, Level level) {
        super(turret, level);
    }

    /**
     * Defines the projectile fired by this turret.
     * Return null if the turret does not fire standard framework bullets.
     */
    @Override
    public EBullet getBullet() {
        return null; 
    }

    /**
     * Configures the turret's classification behavior.
     * Available types: MACHINE_GUN, SINGLE_SHOOT, VOLLEY_SHOTS, ROCKET_SHOTS, ENERGETIC
     */
    @Override
    public Type getTurretType() {
        return ETurret.Type.MACHINE_GUN;
    }

    /**
     * Handles the shooting logic, fire rate, and projectile modifications.
     * Order of parameters inside create(): speed, inaccuracy, power, count, delay, cooldown
     */
    @Override
    public ShootAction handleShoot(ItemStack stack, Entity target) {
        return ShootAction.create(0.0f, 0.0f, 0.0f, 0, 0, 0);
    }
}
```

## Alimentation

Turrets operate using internal fuel and ammunition reserves. They do not store item stacks inside an internal inventory; instead, players feed resources directly to the turret by using the appropriate item, which is consumed to instantly add a specific capacity value to the turret's internal reserve.
However, specifying *which* items a turret accepts can be handled in two ways:

1. **Global Configuration:** Declared globally inside your extended `Settings` *(see [Framework Setup (v. 1)](Framework-Setup))*.
2. **Class-Level Override:** Overridden directly inside your specific turret class (prioritized).

## Module System

Upgrades are applied dynamically in-world: instead of using GUI slots, players upgrade a turret by holding the module in their hand and performing a **Shift + Right-Click** directly on the entity.

* **Upgrading:** Once reached 5 modules, an **Upgrade Module** must be applied to the turret to unlock further upgrades.
* **Health Modules:** These increase the turret's maximum durability by a percentage based on its specific `Type`.
* **Module Caps:** Both Damage Modules and Health Modules are capped at a maximum of 5 by default.
* **Instant Healing:** Applying *any type of module* to the turret will instantly restore its health to 100%.

## Base Behavior

If a turret is placed by a player, it becomes permanently submissive to that player. The turret will never attack its owner unless
by overriding the `isHostile()` method to return `true`. Hostile turrets cannot be interacted with by players and will attack them. 

```java
@Override
public boolean isHostile() {
    return false; // Set to true to create un-interactable enemy turrets
}
```

**Turrets cannot move**. Their rotation speed depends on their scale. The framework automatically adjusts the base rotation speed based on the size of the turret's bounding box (larger turrets turn slower). You can fine-tune the speed of both the head and the cannon/barrel by overriding the throttle speed modifier:

```java
@Override
public float getTrottleSpeedModifier() {
    return 1.0f; // Multiplier to adjust head and barrel rotation speed
}
```

Every `ETurret` provides a custom graphical interface where players can select which specific entity types the turret should target.
`ETurret` relies on a specialized targeting goal built specifically for automated defenses. *Turrets never attack at each other.* To activate the turret's combat logic, you must call `handleTurretBehavior()` inside the `addCustomGoals()` method.

```java
@Override
public void addCustomGoals() {
    // Activates the internal targeting AI with growth rate and base inaccuracy
    this.handleTurretBehavior(0.15f, 1.0f);
}
```

* **`growthRate`:** Defines how the projectile damage scales relative to the turret's level and its installed damage modules. The final damage output is calculated like this:
  `damage = baseDamage + (baseDamage * damageModules * growthRate)`
* **`baseInaccuracy`:** Establishes the baseline projectile spread when the turret fires. A higher value increases the bloom/scatter of the shots, while `0.0f` ensures perfect pixel-precise accuracy.

## ETurretModel

`ETurretModel` extends `AnimatableEMobModel`. Your custom model class needs to fulfill the requirements of `AnimatableEMobModel`. You must also register your inherited `body`, `head`, and `cannon` parts into `ANIMATABLE_PARTS`.

```java
package com.examplemod.client.model;

import software.hacker_E303.pigeon_core.entity.animation.gear.ETurretModel;
import software.hacker_E303.pigeon_core.entity.animation.gear.AnimatableParts;

// No @AutoRegister needed for models
public class ExampleTurretModel extends ETurretModel<YourTurret> {

    public static final ModelLayerLocation LAYER_LOCATION =
        new ModelLayerLocation(Location.create(Path.NONE, "example_turret").from("modid"), "main");

    private final AnimatableParts ANIMATABLE_PARTS;

    public ExampleTurretModel(ModelPart root) {
        super(root);

        // Register parts to expose them directly to the animation engine
        // The identifiers must exactly match the names of your bones
        this.ANIMATABLE_PARTS = new AnimatableParts() 
            .register("Body", this.body)
            .register("Head", this.head)
            .register("Cannon", this.cannon);
    }

    @Override
    public AnimatableParts getAnimableParts() {
        return this.ANIMATABLE_PARTS;
    }

    // bodyParts() and createBodyLayer() follow standard vanilla/Forge practices...
}
```

* **`body`:** Remains completely static, acting as the fixed base of the structure.
* **`head`:** Dynamically handles the horizontal rotation (**Yaw**), allowing a full 360-degree tracking field.
* **`cannon`:** Dynamically handles the vertical rotation (**Pitch**), allowing the barrel to tilt up and down.

Together, these parts transform the stationary entity into a responsive turret capable of seamless tracking. While tracking and traversing, the framework automatically triggers mechanical movement sounds, which can be overridden.
