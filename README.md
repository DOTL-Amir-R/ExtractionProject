# [Project Name] - Extraction Shooter Prototype

**Version:** V0.0.12  
**Status:** Early Alpha / Infrastructure Development  
**Developer:** [Your Name]  

## 📌 Overview
[Project Name] is a prototype for an extraction shooter game. Currently in its early alpha stage, the primary focus of development has been establishing a robust core infrastructure, integrating complex third-party systems, and ensuring a stable foundation for future content and gameplay loops.

## 🚀 Current State (V0.0.12)
- **Level 1 Development:** Currently working on the blockout and foundational logic for Level 1.
- **Core Infrastructure Complete:** The underlying project structure, including version control rules, assembly definitions, and build pipelines, is successfully established.

## ⚙️ Technical Features & Systems
- **First-Person Controller & Weapon Mechanics:** Integrated and customized [NeoFPS / Your FPS System] for robust player movement and gunplay.
- **AI Behavior & State Machine:** 
  - Integrated [Emerald AI / Custom AI].
  - Developed custom Raycast logic with vertical offsets (targeting center-of-mass) to ensure smooth transitions between "Detect/Hunt" and "Engage" states, overcoming Line-of-Sight (LoS) obstruction issues.
- **Project Architecture:** 
  - Strict separation of Editor-only scripts and Build scripts using `#if UNITY_EDITOR` directives to ensure error-free compilation.
  - Managed project dependencies and `.asmdef` files to maintain asset integrity.
- **Version Control:** Configured advanced `.gitignore` rules tailored for Unity, ensuring third-party assets (e.g., NeoFPS, Emerald AI) are excluded to respect copyright and maintain repository efficiency, while preserving critical `.meta` files.

## 🛠️ Development Milestones

### Completed
- [x] Initial project setup and Git configuration.
- [x] Player movement and basic weapon mechanics.
- [x] AI integration and advanced targeting debugging (Raycast fixing).
- [x] Resolution of Build-time compilation errors (CS0122, CS0246).

### In Progress
- [ ] Level 1 design and basic environmental layout.
- [ ] Core extraction loop logic (Spawning -> Looting -> Extracting).

### Upcoming
- [ ] Advanced AI patrol routes and squad behavior.
- [ ] Inventory and loot system integration.

## 💻 Technical Stack
- **Engine:** Unity [Your Unity Version, e.g., 2022.3 LTS]
- **Language:** C#
- **Key Frameworks:** [NeoFPS, Emerald AI]

---
*Note: This repository contains the source code structure. Commercial third-party assets have been excluded from version control as per licensing agreements.*
