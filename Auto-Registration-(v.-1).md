Pigeon Core introduces a decoupled, class-driven registration paradigm that completely removes the need for managing bloated registry holder classes or manual `DeferredRegister` hooks. Instead of storing instances in static fields, you annotate your custom content classes directly. The framework automatically instantiates, maps, and binds them to the game registry.

Once registered, content can be safely retrieved globally from any part of your codebase using central framework utility queries.

## ⚙️ Core Architecture

* **Annotation-Driven ID Binding:** You pass your desired registry name directly as a string parameter inside the `@AutoRegister("your_registry_id")` annotation.
* **Centralized Registry Access:** To reference, manipulate, or use your registered items/blocks later, you query the central core engine (e.g., `PigeonCore.getItem()`) rather than referencing local hardcoded instances.

## 📝 Implementation Guide

To register something, simply extend your desired element and apply the `@AutoRegister` annotation at the class level, specifying its registry path name. Here is an example:

```java
package com.examplemod.elements;

import software.hacker_E303.pigeon_core.main.AutoRegister;

@AutoRegister("pigeon_feather") // Automatically registered as 'yourmodid:pigeon_feather'
public class YourElement extends ... {
}