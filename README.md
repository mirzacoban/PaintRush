# Paint Rush

A first-person multiplayer shooter for 1v1 and 2v2 matches. We made it in 48 hours at Bloom Jam 2026.

**[Download it on itch.io](https://vonzy.itch.io/paint-rush)** for Windows and macOS.

## How a match works

The Colored Team and the Non-Color Team play rounds. The first team to win three rounds wins the match.

1. **Objective phase, 90 seconds.** The Colored Team has to activate three switches. Players who die respawn after 5 seconds. If time runs out, the Non-Color Team wins the round.
2. **Defuse phase, 40 seconds.** The bomb is armed and nobody respawns. The Non-Color Team has to defuse it in time.

## What I worked on

I was one of two programmers. The parts I focused on:

- **Connection:** hosting a match and joining it with a Unity Relay code, including the connection timeout and disconnect handling. See [NetworkBootstrap.cs](Assets/Scripts/Networking/NetworkBootstrap.cs) and [MainMenuUI.cs](Assets/Scripts/UI/MainMenuUI.cs).
- **Player spawning:** the server spawns each player with the right team prefab at a shuffled spawn point. See [PlayerSpawnManager.cs](Assets/Scripts/Networking/PlayerSpawnManager.cs).
- **Grenades:** frag, smoke and flash grenades built on one base class. The server runs the physics and the fuse, then tells every client to play the effect. See the [Grenades](Assets/Scripts/Grenades) folder.

We wrote the round logic, the movement and the weapons together. During the jam one of us worked on a teammate's computer, so the names in the commit history don't always show who wrote what.

## Built with

Unity 6 (6000.0.68f1), C#, Netcode for GameObjects, Unity Relay, Input System, URP, DOTween

## Team

VonZy, EfeCivan, Ltexe (me), HILEM and Clondom
