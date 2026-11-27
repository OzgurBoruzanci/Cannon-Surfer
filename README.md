# Cannon Surfer

A hyper-casual cannon runner with moving obstacles and a destructible castle wall.

## About
The player controls a cannon, shoots targets and moves through a track full of obstacles.

## What's inside
- Cannon movement and shooting (`CannonController`, `CannonMoveController`, `CannonShot`)
- Obstacles: `Pendulum`, `Rotator`, `MovableObs`, `WallMovable`, `FallPlat`, `Bounce`, `KillZone`
- `CastleWallManager` with `FragmentationController` for breaking walls into fragments
- Camera handling (`CameraManager`, `CameraMoveManager`), scene flow (`ScenesManager`) and an FPS display
- `EventManager` (Observer / event-driven communication)

## Tech
- Unity 2020.3.25f1
- C#
- Observer pattern

## Run it
Open the project folder with Unity **2020.3.25f1** (Unity Hub → *Add project from disk*), then open the main scene in `Assets/Scenes` and press Play.

---
Part of my work as a Unity / game developer · [Portfolio](https://ozgurboruzanci.github.io) · [GitHub](https://github.com/OzgurBoruzanci) · [LinkedIn](https://www.linkedin.com/in/%C3%B6zg%C3%BCr-boruzanc%C4%B1-188005226/)
