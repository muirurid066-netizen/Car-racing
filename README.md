# Car Racing Game

A realistic racing game built with Unity and C#.

## Project Overview

This is a full-featured racing game with realistic driving physics, AI opponents, and competitive gameplay.

## Features

- Realistic vehicle physics and handling
- AI-driven opponent cars
- Multiple racing tracks
- Lap-based racing system
- Player controls with acceleration, braking, and steering
- Race management and scoring system
- Collision detection

## Project Structure

```
Assets/
├── Scripts/
│   ├── Car/
│   │   ├── CarController.cs
│   │   ├── CarPhysics.cs
│   │   └── CarInput.cs
│   ├── AI/
│   │   ├── AIController.cs
│   │   └── AIPathFollower.cs
│   ├── Race/
│   │   ├── RaceManager.cs
│   │   ├── LapCounter.cs
│   │   └── Checkpoint.cs
│   ├── UI/
│   │   ├── UIManager.cs
│   │   └── HUD.cs
│   └── Manager/
│       └── GameManager.cs
├── Scenes/
│   ├── MainMenu.unity
│   ├── TrackScene.unity
│   └── GameOver.unity
├── Prefabs/
│   ├── PlayerCar.prefab
│   ├── AICar.prefab
│   └── Checkpoint.prefab
└── Resources/
    ├── Materials/
    ├── Textures/
    └── Audio/

```

## Setup Instructions

1. Clone this repository to your local machine
2. Open the project in Unity (2021.3 LTS or newer recommended)
3. Open the `TrackScene` scene
4. Press Play to test the game

## Controls

- **W/Up Arrow**: Accelerate
- **S/Down Arrow**: Brake/Reverse
- **A/D or Left/Right Arrow**: Steer
- **Space**: Handbrake

## Development

### Required Unity Packages
- TextMesh Pro (for UI)
- Input System (for enhanced input)

## License

MIT License

## Author

muirurid066-netizen
