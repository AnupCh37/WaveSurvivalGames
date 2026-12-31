# Wave Survival Game

A fast-paced 2D top-down survival game built with C++20 and SFML 2.6. Fight through escalating waves of enemies, survive for as long as possible, and set a new personal best.

## Features

- Wave-based enemy progression
- Animated player character and enemies
- Mouse-aimed bow combat
- Tile-based prison environment
- Collision detection
- Health, enemy, and wave UI
- Background music and sound effects
- Intro menu, pause screen, and game-over statistics
- Responsive letterbox scaling

## Controls

| Action | Input |
| --- | --- |
| Move | `W`, `A`, `S`, `D` |
| Aim | Mouse |
| Shoot | Left mouse button |
| Pause / resume | `Esc` or the pause button |

## Screenshots

Screenshots can be added here once the project is packaged or captured.

## Requirements

- Windows 10 or 11
- Visual Studio 2022
- Desktop development with C++ workload
- SFML 2.6.0

The solution targets C++20 and includes `x64` and `Win32` configurations.

## Getting Started

### 1. Clone the repository

```powershell
git clone https://github.com/AnupCh37/WaveSurvivalGames.git
cd WaveSurvivalGames
```

### 2. Install SFML

Download **SFML 2.6.0** for Visual C++ and extract it to a location on your machine.

### 3. Configure the project

Open `WaveSurvivalGame.sln` in Visual Studio, then update the project properties for both the active configuration and platform:

1. Open **Project > Properties**.
2. Under **C/C++ > General > Additional Include Directories**, add the SFML `include` directory.
3. Under **Linker > General > Additional Library Directories**, add the SFML `lib` directory.
4. Under **Linker > Input > Additional Dependencies**, ensure these libraries are included:

```text
sfml-graphics-d.lib
sfml-window-d.lib
sfml-audio-d.lib
sfml-system-d.lib
```

Use the release (`-s` or non-suffixed) variants for Release configurations as needed.

### 4. Build and run

Set the solution configuration to **Debug** or **Release** and the platform to **x64**, then press `F5` or select **Debug > Start Debugging**.

Run the executable from the repository root so relative paths such as `Assets/` and `levels/` resolve correctly.

## Project Structure

```text
WaveSurvivalGames/
├── WaveSurvivalGame/
│   ├── Assets/          # Textures, sprites, fonts, music, and sound effects
│   ├── levels/          # CSV-based tile maps
│   ├── *.cpp / *.h      # Game systems and source code
│   └── main.cpp         # Application entry point
├── WaveSurvivalGame.sln
└── README.md
```

## Core Systems

- **Player**: Movement, animation, health, aiming, and bow firing
- **Enemy**: Enemy movement, health, animation, and combat behavior
- **WaveManager**: Wave progression and player difficulty scaling
- **TileMap**: Tile rendering and map loading
- **Collision**: Player and tile collision checks
- **Menu / Pause**: Main menu, game-over stats, and pause state
- **Sound / Music**: SFML audio and looping background music

## Wave Progression

The game begins with Wave 1 and adds more enemy encounters as waves advance. A short delay appears between defeated waves, while player movement speed and arrow damage increase based on the current wave.

## Development

Open `WaveSurvivalGame.sln` in Visual Studio 2022. Main source files live in `WaveSurvivalGame/`, with assets stored in `WaveSurvivalGame/Assets/` and map data in `WaveSurvivalGame/levels/`.

When changing SFML configuration, keep the library platform, build configuration, and Visual Studio runtime settings consistent.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make a focused change.
4. Open a pull request with a clear description and testing notes.

## Author

Created by [Anup Chaulagain](https://github.com/AnupCh37).

## License

No license file is currently included. Please contact the repository owner before using this project outside personal or educational development.
