# VR Room

An interactive VR room set in a meadow. Explore the room, take an instant photo and open a notebook that plays a narrated poem.

[View room screenshots](https://github.com/ronaldoLS/rs-studio/tree/main/public/images/unity-vr/vr_room) · [Read the notebook interaction](Assets/Scripts/Notebook.cs) · [Review the camera capture changes](https://github.com/ronaldoLS/VR-Room/commit/7a11b91a756b792b241a8538e72e54ca4043cf40)

## Explore the room

- Aim the controller’s teleport ray at the teleport pads. The room settings include toggles for snap turning and distance grabbing.
- Grab objects with the controllers. Hold the instant camera, aim through its viewfinder, and press the trigger to print a photo. Open the notebook to trigger its narration.

## What I implemented

- Configured grab interactions, teleport destinations and world-space controls for room settings and reset.
- Integrated the course’s camera interaction and adapted its capture pipeline for the Quest target. The [camera script](Assets/_Course%20Library/Scripts/Polaroid-Scripts/Polaroid.cs) renders the viewfinder into a 256 × 256 RenderTexture and reads the frame into a Texture2D at the end of the frame. The [photo script](Assets/_Course%20Library/Scripts/Polaroid-Scripts/Photo.cs) applies the image to the URP material’s BaseMap and animates the print ejection. The [capture and material change](https://github.com/ronaldoLS/VR-Room/commit/7a11b91a756b792b241a8538e72e54ca4043cf40) is recorded in the project history.
- Added a [notebook interaction](Assets/Scripts/Notebook.cs) that plays narration when opened and a [clock](Assets/Scripts/Clock.cs) driven by the [day–night cycle](Assets/Scripts/DayNightCycle.cs).

## Learning context

I customized the VR Room project from Unity Learn’s Create with VR course in the VR Development pathway. The starting point was Unity’s XR scene and Course Library. See the [course asset notices](Assets/_Course%20Library/Licenses.txt) for third-party credits and terms.

## Open in Unity

1. Install Unity **6000.4.6f1** in Unity Hub. Add Android Build Support with the SDK, NDK and OpenJDK modules if you plan to build for Quest.
2. Add the cloned repository root to Unity Hub and let Unity resolve the [packages](Packages/manifest.json), which include XR Interaction Toolkit 3.4.1, URP 17.4.0, Oculus XR Plugin 4.5.4 and OpenXR 1.16.1.
3. Open [Ronaldo Room](Assets/Scenes/Ronaldo%20Room.unity). Use a configured headset to try the interactions.

## Preview

A public walkthrough showing teleportation, the instant camera and the narrated notebook is pending.

[View the room screenshots](https://github.com/ronaldoLS/rs-studio/tree/main/public/images/unity-vr/vr_room).
