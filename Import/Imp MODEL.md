# GUIDE FOR IMPORTING MODELS

## Requirements
Your Model and its Textures\
[Blender 4.1.1](https://download.blender.org/release/Blender4.1/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)


## Usage
Open Sega NN tools in the toolbox in Blender (`N` opens the panel) \
Select `Model .*no` under `Import` and choose your file to extract.\
Please ensure your model is extracted and textures are either DDS or PNG files.
### Settings
When you select a file, the `Format` value will choose the appropriate format. However, you will need to select the game. \
As most games use slightly different variations of the same format, not setting the format may work occasionally, BUT \
It is important to set the game as different games have different vertex and material set-ups, which may lead to the importer not working.

`Simple materials (for export)` should be on if you intend to export this model out of Blender. If you don't, it is suggested to turn it off as that means the materials will be more accurate.\
`Hide null bones` should be off if you intend to import animations.\
The rest of the settings are self-explanatory, however you can hover on a setting to see some information about them.\
Please note that at this time Models with Pose data stored may have issues with animation importing.
### Resolving issues
#### My Model is sideways
That is intentional.
#### My Model is missing textures
Please ensure you have your models textures in the same folder as the model, or in a subfolder (if you have `Recursive texture search` on.)\
Check if your textures are DDS or PNG formats. If they aren't, please convert them.\
If all else fails, it is likely that the texture name stored inside the model is incorrect, or the games developer changed the textures name without updating it in the model.
In the case that the texture data in the model file is inaccurate, you will have to assign the missing textures yourself.
##### Assigning missing textures
- For simple and complex materials you will have to add the missing texture to each individual material
- For the new complex materials, as of writing only GNO: 
  1. Add your images to blender by selecting `UV Editing` on the topbar, and in the leftside screen / uv editor, select `Open` and add the missing images to Blender.
  2. Then, go back to `Layout` on the topbar, and select the armature of your model. Go into the `ITEM` sidebar, scroll to `NN Settings`, and then to `NN Textures`.
  3. From there, add the missing images to where it says `Image`, and then select `Sync Textures`. This will set the 
#### My Models textures are pink
If a texture shows up as pink, that means blender couldn't read the texture file. The files data may be incorrect or corrupted.
#### My Model, using simple materials, has the wrong diffuse texture associated
This is likely because the model uses the `User` value which allows them to overwrite the material data they've set with anything they want.\
There isn't anything I can do about this, and I've tried to make the tool guess what it should be, but having this always be accurate is not feasible as it would take a very long time to document every user version for every game and what they do.
#### My Model, using complex materials, looks weird
This is likely due to user being set, which overrides material data, or other values being set that blender doesn't have an equivalent of.
#### Importing a model crashes Blender or throws an error
Please ensure you selected the correct game type. If the error is from a model you exported, there is likely an issue with the model itself.\
If you can't resolve the issue, please contact me in the sega nn tools discord.
#### My game isn't listed in the game drop down
You can try other formats and see if they will work, but otherwise contact me so I can add support.