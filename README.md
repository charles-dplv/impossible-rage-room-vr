# Rage Room VR

*[Version française](README.fr.md)*

**The project**: a rage room in an impossible space. You break the objects in the room (by hand, by throwing
them or with the bat), then walk around the walls in the middle to enter a new room, even though you actually
stay in the same place. If you go back, you find the previous room, still broken.

**Impossible space**: a trigger (RoomDetector) swaps the room's contents while the player is behind the walls
and cannot see it. RoomManager keeps the rooms already visited in a dictionary.

**Generation**: each room is generated from a seed (its number), and the furniture is placed with Poisson disk
sampling (Bridson) so that pieces don't overlap. The objects are prefabs made of a few stretched cubes.

**Breaking**: on load, CubeCutter cuts each prefab into small cubes. Breakable looks at the speed and impulse
of the impact (J = μv); if it exceeds a threshold, the cubes that were hit come loose, and a breadth-first
search splits the object into pieces. The number of cubes per room is capped (about 1,100) to run on the Quest.

**Without a headset**: only in the Unity editor, not in the build. If you enable the DesktopPlayer GameObject
in MainScene, it replaces the XR rig and you play with keyboard and mouse. WASD (ZQSD on AZERTY) + mouse, left
click to grab / throw / hit, right click to drop, Esc to release the mouse.

**What should come next**: for now, an object breaks the same way everywhere: a table hit on its top or on a
leg reacts the same. Breaking should depend on where it is hit, for example a leg that breaks more easily and
brings the top down. It would also need materials (wood, glass, metal...), each with its own strength, instead
of thresholds tuned object by object. Finally, all prefabs are deliberately very blocky. They should be tested
with round objects (vase, ball...) and, depending on the result, CubeCutter adapted so it can cut round shapes
too.

## Built with

Unity 6000.3.25f1 · Universal Render Pipeline 17.3 · XR Interaction Toolkit 3.3.2 · OpenXR 1.16.1 · Meta Quest

## Getting started

1. Install [Git LFS](https://git-lfs.com) before cloning: the models, sounds and textures are stored with it.
2. Open the project in Unity 6000.3.25f1 (Unity Hub), then `Assets/Scenes/MainScene.unity`.
3. To play on a Meta Quest, switch the build platform to Android and use *Build and Run* with the headset
   plugged in. To play without a headset, see *Without a headset* above.

The scripts are in [`Assets/Scripts`](Assets/Scripts).

## Sources

- Bridson (2007). Fast Poisson Disk Sampling in Arbitrary Dimensions.
  https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf
- Collision impulse and reduced mass: https://en.wikipedia.org/wiki/Collision_response
- XR Interaction Toolkit 3.3: https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.3/manual/index.html
