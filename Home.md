# Tactical RPG Codebase Wiki

Welcome to the `godot-tactical-rpg` wiki!

This guide will help you understand the structure and key components of the codebase.

## Project Overview

This project is a tactical RPG framework built for Godot using GDScript. 

### Features

- Turn-based combat system
- Grid-based map
- Character classes
- Advanced camera handling
- Mouse & Keyboard support
- Gamepad/Controller support
- Single-player gameplay
- Toggleable debugger features

  ![358905181-8098806a-92f6-4ee4-9450-b598093df7d7](https://github.com/user-attachments/assets/ad9755b5-c375-4ad8-a851-efcfc617b272)

### Coding Standards

This project tries its best to adhere to the below rules:
- Follow the [GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html)
- Use static typing for better performance and code clarity
- Implement thorough in-editor documentation using GDScript comment standards

  ![358904864-47ee9852-2408-4879-8975-220fb266120a](https://github.com/user-attachments/assets/6aeb02c7-e062-496f-81f5-b13b682d2d92)

## Project Structure

We use a shared-assets architecture, which is meant to facilitate scalability & maintenance.
Though it's a great system for the above goals, it can be a bit... Daunting, at first!

But do not fret -- here is a guide to navigating the codebase.

### High-Level Structure Overview
![65bb6862-6e84-4149-af5a-047a04f413eb](https://github.com/user-attachments/assets/daa66fdc-bb70-401e-b9de-2cbd957ce545)

### Detailed Project Architecture
[WIP dedicated article](https://todo.todo/wip)

## Getting Started

1. Familiarize yourself with the `main.gd` script to understand how the game initializes.
2. Explore the `TacticsLevel` class to see how combat flows are managed.
    a. TacticsArena is in charge of loading and initialising the map and its tiles. Takle a look here to understand grid and pathfinding mechanics.
    b. TacticsParticipant is where the bulk of the combat turn logic lives.
    c. Check `TacticsPawn` to see how individual units are implemented.

## Extending the Codebase

### Add Character Classes
To add new character classes, create new resource files in the `data/models/world/stats/expertise/` directory.

### Add mechanics
For new gameplay mechanics, consider adding new service classes to handle the logic. Service classes are nested under their resource folder in `/data/modules`

### Add UI Elements
UI extensions should be added to the `data/modules/ui/` directory.

### Performance Considerations

- The codebase is designed to be lightweight and scalable
- Use the provided utility classes (e.g., `CalcVector`) for optimized calculations
- Leverage the modular structure to keep individual components focused and efficient

For more detailed information on specific components, please refer to the individual pages in this wiki.