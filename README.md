# CharacterMovement1

A first-person character controller for Unity: walk, jump, mouse look, and hitscan shooting, all in one script.

## Requirements

- Unity (any version that supports `CharacterController`)
- Legacy **Input Manager** (Edit > Project Settings > Player > Active Input Handling set to *Input Manager (Old)* or *Both*)

## Setup

1. Create a player GameObject and add a **Character Controller** component. The script requires it and adds it automatically.
2. Attach `CharacterMovement1.cs` to the player.
3. Make your **Camera** a child of the player and drag it into the `Player Camera` field.
4. *(Optional)* Create an empty child at the tip of your gun and assign it to `Gun Muzzle`. It is used only when no camera is assigned.
5. Press Play.

## Controls

| Input | Action |
|---|---|
| W / A / S / D | Move |
| Mouse | Look around |
| Space | Jump |
| Left Mouse Button (Fire1) | Shoot (hold for automatic fire) |

## Inspector Settings

| Setting | Default | Description |
|---|---|---|
| Move Speed | 6 | Walking speed in units per second |
| Gravity | -9.81 | Downward acceleration |
| Jump Height | 1.5 | Jump height in units |
| Player Camera | none | Camera that pitches up and down |
| Mouse Sensitivity | 2 | Look speed |
| Gun Muzzle | none | Fallback raycast origin |
| Shoot Range | 100 | Maximum raycast distance |
| Damage | 25 | Damage per hit (not applied yet, see below) |
| Fire Rate | 0.2 | Seconds between shots |

## How It Works

- **Look:** the mouse pitches the camera (clamped to -90 to 90 degrees) and rotates the player body left and right.
- **Movement:** `CharacterController.Move` handles walking and gravity, with a ground check and jump.
- **Shooting:** a raycast fires from the camera (or the muzzle) along its forward direction and logs the name of whatever it hits.

## Known Limitations / TODO

- Damage is not applied yet. The hit currently only logs to the console.
- No enemy health or death logic.
- No muzzle flash, sound, or ammo system.

## License

Add your license here.
