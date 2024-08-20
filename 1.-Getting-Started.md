# Getting Started

1. Familiarize yourself with the `main.gd` script to understand how the game initializes.
2. Explore the `TacticsLevel` class to see how combat flows are managed.
    a. TacticsArena is in charge of loading and initialising the map and its tiles. Takle a look here to understand grid and pathfinding mechanics.
    b. TacticsParticipant is where the bulk of the combat turn logic lives.
    c. Check `TacticsPawn` to see how individual units are implemented.

# Extending the Codebase

## Add Character Classes
To add new character classes, create new resource files in the `data/models/world/stats/expertise/` directory.

## Add mechanics
For new gameplay mechanics, consider adding new service classes to handle the logic. Service classes are nested under their resource folder in `/data/modules`

## Add UI Elements
UI extensions should be added to the `data/modules/ui/` directory.

## Performance Considerations

- The codebase is designed to be lightweight and scalable
- Use the provided utility classes (e.g., `CalcVector`) for optimized calculations
- Leverage the modular structure to keep individual components focused and efficient

For more detailed information on specific components, please refer to the individual pages in this wiki.