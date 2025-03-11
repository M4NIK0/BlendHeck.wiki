# Overview

This is the main feature of this add-on, creating [point definitions](https://heck.aeroluna.dev/animation/tracks-and-points/?h=pointdef#point-definitions) for your beatmap.

# Prerequisites

You need to select and load a map to be able to export and edit paths data (see [Panels page](Panels#Map%20File)).

# Keyframes

Keyframes paths uses Blender's key animation system.

If you don't know how to use keyframes on Blender, see this [video](https://www.youtube.com/watch?v=8gi9lUYMRcI).

## Keyframes path panel

![image](https://github.com/user-attachments/assets/7bdc02bd-0b92-4159-b578-b6dd43007a48)

### Path type

Set the path type (currently Keyframes if you are reading this)

### Export

Enabled by default, disable it if you don't want to export the given path to the beatmap.

### Property

Target property from which getting keyframes from (you can select Position, Rotation or Scale)

### Start/End Frame

Range of frames to get keyframes and map them for export.

### Remove Path Data

Removes current path data from the object.

## TL;DR - Creating keyframe path data

To create keyframe path data:
- Select an object
- Add path data to the object via the Vivify panel
- Set path type to "Keyframes"
- Select the property you want to export as a path
- Edit frame range (necessary to get the right keyframes)

![keyframe set example](https://github.com/user-attachments/assets/553e0f04-1448-4ee0-930d-ec0f37dc040e)

# Custom/Curves

Custom/Curves are made for specific and non-keyframe paths like Bézier curves:

![curve](https://github.com/user-attachments/assets/04428f99-aed2-4150-890a-a486d0f8ac3e)
