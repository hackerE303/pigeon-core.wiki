## Introduction

Welcome to the Pigeon Core wiki!

Pigeon Core is architectural middleware designed for high-performance Minecraft mod development, prioritizing deep cross-mod integration and automated system registrations. To maintain maximum internal stability and robust API behavior, the framework targets specific environment baselines rather than wide, volatile version ranges. This documentation outlines the officially supported game versions, underlying mod loaders, and current development cycles. Developers should align their development environments with these exact specifications to guarantee feature compatibility and avoid runtime registry conflicts.

## Supported Environments

The table below details the current compatibility matrix for Pigeon Core. Ensure your development environment matches these baselines before reporting environment-related issues.

| Loader Version | Geckolib Version | Status |
| --- | --- | --- |
| Forge-1.20.1 `47.3.0`+ | Geckolib `4.8.2`+ | Working On |

> ⚠️ **Future Porting Roadmap** Back-porting to older Minecraft versions (such as 1.19.2 or 1.18.2) is strictly **not planned**. Development resources are fully committed to stabilizing the 1.20.1 Forge ecosystem before expanding native support to NeoForge.

## Framework Versions

- 📁 **Forge (1.20.1)**
  - 📁 **Initialization**
    - [Framework Setup (v. 1)](Framework-Setup-(v.-1))
    - [Auto Registration (v. 1)](Auto-Registration-(v.-1))
    - [Cross Mod Compatibility (v. 1)](Cross-Mod-Compatibility-(v.-1))
  - 📁 **Elements** *(Standard Components)*
    - [GUIs (v. 1)](GUIs-(v.-1))
    - [Mobs (v. 1)](Mobs-(v.-1))
    - [Items (v. 1)](Items-(v.-1))
    - [Configs (v. 1)](Configs-(v.-1))
    - [Resources (v. 1)](Resources-(v.-1))
