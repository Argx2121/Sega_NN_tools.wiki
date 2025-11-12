# GUIDE FOR IMPORTING CAMERAS

## Requirements
Your Camera\
[Blender 4.1.1](https://download.blender.org/release/Blender4.1/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)


## Usage
Open Sega NN tools in the toolbox in Blender (`N` opens the panel) \
Select `Camera .*nc, .*nd` under `Import` and choose your file to extract.
### Settings
When you select a file, the `Format` value will choose the appropriate format, as game is not required it is not listed.\
Store with fake user will make sure Blender doesn't delete the animation when you don't have it assigned to any rigs.
### Resolving issues
#### There is no way to import animations / there are no animations
Animations are stored as part of the camera file. If a camera file is read the animations are read with it, as long as they exist.\
Files ending with .*nd contain animations, files ending with *nc do not.
#### Importing crashes Blender or throws an error
If you can't resolve the issue, please contact me in the sega nn tools discord.
