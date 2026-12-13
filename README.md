# UE_Project
my Final Project on Unreal Engine

## 3D Platformer & Boss Fight — Unreal Engine 5.7.4

**Author:** Zaken Batyr (`healarrie`)  
**Engine:** Unreal Engine 5.7.4  
**Repository:** https://github.com/healarrie/UE_Project

## Deliverables
- **Packaged Windows Build (`.zip` on Google Drive):** https://drive.google.com/file/d/10QI8pmjjRJxXvJT03mpg1BwagyDy_2NG/view?usp=sharing
- **Main Gameplay Walkthrough (`1LVL`, `BossLVL`, `FinalRewardLVL`):** https://youtu.be/NymujZDYfSU
- **Additional Level 1 (`LVL_UpsideDown`):** https://youtu.be/-4kO6cdCN8Q
- **Additional Level 2 (`LVL_Museum`):** https://youtu.be/SenCoHFuFCY
- **Source Code Repository:** https://github.com/healarrie/UE_Project

## Controls
- **W / A / S / D** — Move character
- **Space** — Jump
- **Shift** — Sprint / speed movement
- **Esc** — Pause / exit or level complete navigation
- **K** — Debug shortcut to defeat the boss quickly

## Core Mechanics & Project Architecture
- **Game Instance (`GI_MyGame`):** Tracks and resets `CoinsCounter` and lives across levels so score and counters stay consistent during stage transitions.
- **Checkpoints, Respawns & Hazards:** Implemented via `BP_Checkpoint`, `BP_Killzone`, `BP_SplineCamera` / `BP_SideSplineCamera`, and `BP_MovingHazard` (boulder hazards and breakable objects) alongside collectable coins (`BP_Coin`).
- **Level Completion & Victory Flow:** Handled via `BP_LevelEndTrigger`, `BP_Portal`, and `BP_VictoryTrigger` together with UMG widgets (`WBP_HUD`, `WBP_GameOver`, `WBP_LevelComplete`, `WBP_Victory`, `WBP_Boss`), with proper `Esc` handling, cursor visibility, and input mode switching.
- **Boss Encounter (`BP_Boss` & `BossLVL`):** Multi-stage hammer boss (`100.0` MaxHP, `25.0` damage per head stomp across four stomps, spin attack, patrol movement, and `WBP_Boss` health UI) with `K` debug defeat and transition to `FinalRewardLVL`.
- **Additional Levels (`LVL_UpsideDown`, `LVL_Museum`):** Extra playable stages showcased in the dedicated gameplay videos.
- **Performance & Packaging Setup:** Configured scalability and texture streaming settings in `DefaultEngine.ini` and disabled on-screen debug clutter for clean packaged builds.

## How to Run
1. **Play the Packaged Build:** Download the `.zip` archive from Google Drive, extract all files to a folder, and run the `.exe` inside the packaged build directory.
2. **Open in Unreal Editor:** Clone `https://github.com/healarrie/UE_Project`, open `UE_project.uproject` in **Unreal Engine 5.7.4**, and load `1LVL`, `BossLVL`, `FinalRewardLVL`, `LVL_UpsideDown`, or `LVL_Museum`.
