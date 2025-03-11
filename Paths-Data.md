# Overview

This is the main feature of this add-on, creating [point definitions](https://heck.aeroluna.dev/animation/tracks-and-points/?h=pointdef#point-definitions) for your beatmap.

# Prerequisites

You need to select and load a map to be able to export and edit paths data (see [Panels page](Panels#Map%20File)).

# Note

You can create multiple paths data per object to export multiple properties or separated paths.

# Keyframes

Keyframes paths uses Blender's key animation system.

## Note

To export multiple properties with keyframes, you simply can add multiple paths data and select your target properties. 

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

# Curve/Custom

Curve/Custom are made for specific and non-keyframe paths like Bézier curves, it samples a few points on the curve to create a point definition for your beatmap.

![curve](https://github.com/user-attachments/assets/e8f970c6-1979-45ec-8a36-e3f9e5f7d4ff)

## Note

When exporting a Curve/Custom path, all properties names will be slightly changed taking the name you defined and a suffix:

- \<name\>_pos: Position of your object
- \<name\>_rot: Rotation of your object
- \<name\>_scale: Scale of your object

## Curve/Custom path panel

![image](https://github.com/user-attachments/assets/7109a225-d5ce-4aed-b41b-6bd970fa5fb3)

### Path Type

Set the path type (currently Curve/Custom if you are reading this)

### Export

Enabled by default, disable it if you don't want to export the given path to the beatmap.

### Export Position/Rotation/Scale

Enabled by default, lets you select which property to export/sample from your animation.

### Steps

Amount of samples between start and end frame (avoid setting this value too high as it could cause errors because of how Blender works).

### Start/End Frame

Range of frames from which samples are exported.

## TL;DR - Creating Curve/Custom path data

- Select an object
- Add path data to the object via the Vivify panel
- Set path type to "Curve/Custom" (if not default for some reason)
- Enable/Disable properties you want or not to export
- Set your frames range
- Set your steps amount

![curvetldr](https://github.com/user-attachments/assets/e8887f5d-ee04-42c1-9163-c29abd8b4396)
