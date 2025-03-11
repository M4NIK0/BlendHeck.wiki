# Overview

When the add-on is installed on Blender 4.3, you will find a new Vivify category on the right of the main viewport, which will be your best friend when editing/exporting path data.

You will see some panels at this place:
- Paths
- Map Data
- Vivify

# Panels screenshot

![image](https://github.com/user-attachments/assets/2bf2288d-fbe7-4e28-9e7a-fa9a911ef8ea)

# Main panel

This panel concentrates all the main features you will find in the add-on, such as adding path data to an object, opening a map file and saving your data to the file.

## Add Path Data

This button will add a path data to all selected objects, defaulting their values to "Custom/Curve" which can be changed later.

## Export Selected/All Paths

This button will export your defined paths to the internally loaded beatmap as [point definitions](https://heck.aeroluna.dev/animation/tracks-and-points/?h=pointdef#point-definitions) (it **does not save** the data to the map, so consider saving yourself)

## Map File

This is where you put/select you beatmap file (ExpertStandard.dat for example)

## Load Map File

Loads the selected map, replacing any already loaded beatmap internally. (Refresh your map data if you also work with Chromapper for example)

## Save Map Data

Saves the loaded beatmap inside the selected file. (JSON format for BeatSaber, in one line, consider using VSCode with some formatter to check your data)

## Save Map Data With Blend File [EXPERIMENTAL]


Disabled by default, enable this if you want to automatically save the beatmap data to the file when you save your Blender scene.

## Convert To Unity Coordinates

Enabled by default, disabling this will result in future exports to export raw data from Blender coordinates system, keep it enabled if you need something simple to work with.

# Paths

This panel will your selected objects path data, if any.

# Map Data

This panel will display your loaded beatmap [point definitions](https://heck.aeroluna.dev/animation/tracks-and-points/?h=pointdef#point-definitions) and allow you to preview, edit or remove them.

**PLEASE NOTE YOU ONLY CAN REMOVE THIS DATA FOR NOW, I AM WORKING ON THE PREVIEW AND EDITION**
