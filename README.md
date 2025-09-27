# Trapped (Unity 3D Game Project)

A 3D first-person collection game built with Unity Engine featuring player movement, collectible items, enemies, and multiple levels.

## 🎮 Game Overview

This is a first-person 3D game where players navigate through levels, collect items to earn points, avoid enemies that reduce their score, and reach the goal to progress to the next level. The game features mouse-look camera controls, WASD movement, and a scoring system.

### Key Features

- **First-Person Perspective**: Mouse-look camera with WASD movement controls
- **Collectible System**: Pick up items to increase your score
- **Enemy AI**: Patrolling enemies that reduce your score when touched
- **Multiple Levels**: Progress through different levels with win conditions
- **Score Tracking**: Real-time score display with TextMeshPro UI
- **Main Menu**: Game launcher with Play and Quit functionality

## 🎯 Gameplay

- **Movement**: Use WASD keys to move, mouse to look around
- **Objective**: Collect items (+10 points each) and reach the goal
- **Hazards**: Avoid enemies (-10 points when touched)
- **Progression**: Complete levels to advance to the next one

## 🛠️ Technical Details

### Unity Version
- Built with Unity 2023.3+ using Universal Render Pipeline (URP)
- Compatible with Unity Editor on Windows, macOS, and Linux

### Core Scripts

#### Player Systems
- **`PlayerMovement.cs`**: Handles WASD movement and mouse rotation for the player capsule
- **`CameraFollow.cs`**: Third-person camera that follows the player with mouse look
- **`MouseLook.cs`**: Alternative first-person mouse look controller

#### Game Systems
- **`GameManager.cs`**: Singleton pattern game manager handling:
  - Score tracking and UI updates
  - Game state management
  - Scene persistence (DontDestroyOnLoad)
  - Win conditions and game restart functionality

#### Interactive Objects
- **`Collectible.cs`**: Trigger-based collectible items that add points when picked up
- **`Enemy.cs`**: AI-controlled patrolling enemies that move between two points
- **`Goal.cs`**: Level completion trigger with win text display and scene transition

#### UI Systems
- **`MainMenu.cs`**: Main menu controller with Play Game and Quit buttons

### Project Structure

```
Assets/
├── Scripts/
│   ├── GameManager.cs          # Core game management
│   ├── PlayerMovement.cs       # Player movement controller
│   ├── CameraFollow.cs         # Camera follow system
│   ├── MouseLook.cs           # Mouse look controller
│   ├── Collectible.cs         # Collectible items
│   ├── Enemy.cs               # Enemy AI behavior
│   └── Goal.cs                # Level completion system
├── Scenes/
│   ├── MainMenu.unity         # Main menu scene
│   ├── Level 1.unity          # First game level
│   └── Level 2.unity          # Second game level
├── Prefabs/
│   └── Capsule.prefab         # Player character prefab
├── Materials/                 # Visual materials for objects
│   ├── base.mat
│   ├── blue_metallic.mat
│   ├── magenta_shine.mat
│   └── yellow_shine.mat
└── InputSystem_Actions.inputactions  # Input system configuration
```

## 🔧 Setup Instructions

### Prerequisites
- Unity 2023.3 or later
- Universal Render Pipeline (URP) support

### Installation
1. Clone or download this repository
2. Open Unity Hub
3. Click "Open" and select the project folder
4. Wait for Unity to import all assets and compile scripts
5. Open the `MainMenu` scene to start

### Build Settings
1. Go to **File > Build Settings**
2. Add scenes in this order:
   - `MainMenu.unity` (Index 0)
   - `Level 1.unity` (Index 1)  
   - `Level 2.unity` (Index 2)
3. Select your target platform and build

## 🎮 Controls

| Input | Action |
|-------|--------|
| W, A, S, D | Move forward, left, backward, right |
| Mouse Movement | Look around / Camera rotation |
| ESC | Unlock cursor (development) |

## 📦 Dependencies

The project uses the following Unity packages:

### Core Packages
- **Universal Render Pipeline (17.1.0)**: Modern rendering pipeline
- **Input System (1.14.0)**: New Unity input system
- **TextMeshPro (via UGUI 2.0.0)**: Advanced text rendering for UI
- **Visual Scripting (1.9.7)**: Node-based scripting support

### Development Tools
- **Unity Collaborate Proxy (2.9.3)**: Version control integration
- **Test Framework (1.5.1)**: Unit testing support
- **Timeline (1.8.7)**: Animation and sequencing tools

### IDE Support
- **Visual Studio (2.0.23)**: Visual Studio integration
- **JetBrains Rider (3.0.36)**: Rider IDE support

## 🏗️ Architecture Patterns

### Singleton Pattern
- `GameManager` uses singleton pattern to ensure single instance across scenes
- Persists score and game state between level transitions

### Component-Based Architecture
- Each gameplay feature implemented as separate MonoBehaviour components
- Modular design allows easy attachment to different GameObjects

### Event-Driven Design
- Trigger-based interactions for collectibles and goals
- Clean separation between detection and response logic

## 🚀 Features in Development

The project structure suggests potential for:
- Multiple level progression system
- Enhanced enemy AI patterns
- Power-ups and special collectibles
- Audio system integration
- Particle effects for collectibles and goals

## 🐛 Known Issues

- `MouseLook.cs` requires manual assignment of `playerBody` in Inspector
- Scene transitions may require proper build settings configuration
- Cursor lock state management needs refinement for different platforms

## 🤝 Contributing

When contributing to this project:
1. Maintain the existing code style and commenting
2. Test all changes in Unity Editor before committing
3. Ensure all public variables are properly exposed in Inspector
4. Update this README when adding new features or systems

## 📄 License

This project is created as a game development portfolio piece. Please respect any third-party assets and Unity's licensing terms.

---

**Project Status**: Active Development  
**Unity Version**: 2023.3+  
**Platform**: PC (Windows/macOS/Linux)  
**Genre**: First-Person Collection Game