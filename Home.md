## Introduction

Welcome to the Pigeon Core wiki!

Pigeon Core is architectural middleware designed for high-performance Minecraft mod development, prioritizing deep cross-mod integration and automated system registrations. To maintain maximum internal stability and robust API behavior, the framework targets specific environment baselines rather than wide, volatile version ranges. This documentation outlines the officially supported game versions, underlying mod loaders, and current development cycles. Developers should align their development environments with these exact specifications to guarantee feature compatibility and avoid runtime registry conflicts.

## Supported Environments

The table below details the current compatibility matrix for Pigeon Core. Ensure your development environment matches these baselines before reporting environment-related issues.

| Minecraft Version | Mod Loader | Minimum Loader Baseline | Framework Version | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1.20.1** | Forge | `47.3.0`+ | `1.0.0-Snapshot` | Working On |
| **1.20.1** | NeoForge | *TBD* | `Pending` | Planned (Post-Stability) |

> ⚠️ **Future Porting Roadmap**
> Back-porting to older Minecraft versions (such as 1.19.2 or 1.18.2) is strictly **not planned**. Development resources are fully committed to stabilizing the 1.20.1 Forge ecosystem before expanding native support to NeoForge.

---

## 🌳 Documentation Tree & Navigation

Select your target version and loader below to navigate to the specific module documentation, API references, and implementation guides:

└─ 📁 **Minecraft 1.20.1**
   ├─ 📁 **Forge** *(Active Development)*
   │  ├─ 📄 [[Installation & Setup]]
   │  │
   │  ├─ 📁 **Core Architecture**
   │  │  ├─ 📄 [[Auto Registration]]
   │  │  └─ 📄 [[Cross Mod Compatibility]]
   │  │
   │  ├─ 📁 **Feature Modules**
   │  │  ├─ 📄 [[Blocks & Items]]
   │  │  ├─ 📄 [[GUIs & Overlays]]
   │  │  ├─ 📄 [[Factions System]]
   │  │  ├─ 📄 [[Vehicle Framework]]
   │  │  └─ 📄 [[Gun Mechanics]]
   │  │
   │  └─ 📁 **Third-Party Ecosystem**
   │     └─ 📄 [[GeckoLib 4 Integration]]
   │
   └─ 📁 **NeoForge** *(Planned)*
      └─ 🚏 *Documentation will be initialized upon loader migration.*