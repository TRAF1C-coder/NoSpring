# Changelog

This document records the major changes made to the Winter project.

## [0.1.5] — 2026-12-27

### First Public Release

- Release of the first experimental game prototype.
- Showcase of the project's current state.
- Beginning of public development.

### Notes

The project is currently in the early stages of development. Gameplay mechanics, graphics, models, and animations may change with future updates.

## [0.1.6] — 2026-12-27

### Project
- The game has been renamed from Winter to No Spring.

### Equipment and inventory
- Added a dedicated equipment slot for the field kit. Wearing it provides armor and expands inventory capacity from 10 to 15 slots.
- Equipment can be removed, changing the character's appearance and disabling its armor protection. Remaining armor is preserved when the kit is removed.
- Added drag-and-drop item management with saved inventory layouts. Pistols and rifles can now be moved between the inventory and weapon slots.
- Added quick-use slots (Z, X, C) for consumables, allowing players to use food and medkits without opening the inventory.
- Food and medkits can now also be used by double-clicking them in the inventory.
- Added a new field kit icon based on its in-game 3D model.

### Introduction and audio
- Added original narration recorded by the developer for the opening cinematic.
- Reworked cinematic timing and synchronized subtitles with the narration.
- Removed the temporary voice line from the opening campfire scene.

## [0.1.7] — 2026-12-27

### World and Environment

- Significantly redesigned and expanded the starting location.
- Increased the number of buildings in the starting area from 5 to 11.
- Added a new residential district featuring 10 buildings, including an accessible three-story building with furnished interiors.
- Added garages, a boiler house, an abandoned vehicle, and a utility courtyard.
- Improved architectural variety, including building facades, roof designs, floor counts, and levels of structural damage.
- Added collapsed floors, damaged balconies, exposed reinforcement bars, furniture, and environmental details.
- Added an abandoned bus, a shop, a wooden house with a veranda, and playground swings.
- Improved the winter atmosphere with additional snow and icicles.

### Audio

- Added distinct footstep sounds for snow and hard surfaces.
- Introduced eight sound variations for each surface type to reduce repetition.
- Synchronized footstep sounds with character movement.
- Reduced footstep volume while crouching.
- Added spatial NPC footstep audio with directional sound and distance-based attenuation.

### Bug Fixes

- Fixed collision issues with damaged walls, balconies, railings, and window frames.
- Fixed collision issues with furniture and abandoned bus components.

### Technical Improvements

- Created new environmental assets without introducing third-party dependencies.
- Successfully tested environmental collisions, stair navigation, footstep synchronization, and spatial NPC audio.

### Notes

This update focuses on expanding the game world, improving environmental detail, and creating a more immersive atmosphere.

NoSpring remains in early development, and all gameplay systems and visual elements are subject to further improvements.
