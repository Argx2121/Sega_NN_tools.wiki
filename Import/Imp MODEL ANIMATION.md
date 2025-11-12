# GUIDE FOR IMPORTING MODEL ANIMATIONS

## Requirements
Your Models Animations\
[Blender 4.1.1](https://download.blender.org/release/Blender4.1/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)


## Usage
Select the Armature of the Model that you are importing the animations of.\
Open Sega NN tools in the toolbox in Blender (`N` opens the panel) \
Select `Morph .*ng` under `Import` and choose your file to extract, if you are importing the models morphs.\
You may have to select the game to extract, if you are importing the models morphs, but for the majority it won't be a problem if you don't select the game.\
Select `Morph Anim .*nf` under `Import` and choose your file to extract, if you are importing the models animations for morphs.\
Select `Bone Anim .*nm` under `Import` and choose your file to extract, if you are importing the models bone animations.\
Select `Material Anim .*nm` under `Import` and choose your file to extract, if you are importing the models material animations.

### Settings
When you select a file, the `Format` value will choose the appropriate format. However, you may need to select the game if you're importing morphs, but it's unlikely. \
For the other animation types, you don't have to select the format.\
Store with fake user will make sure Blender doesn't delete the animation when you don't have it assigned to any rigs.

### Useful tips
If you suspect the game stores the same animation 500 times you can use a code to remove duplicates using a hash.\
On Windows you can use this powershell script:\
`Get-ChildItem -Path "C:\Pathtofilefolder" -File -Recurse | Group-Object -Property Length | Where-Object {$_.Count -gt 1} | Select-Object -ExpandProperty Group | Get-FileHash | Group-Object -Property Hash | Where-Object {$_.Count -gt 1} | ForEach-Object {$_.Group | Select-Object -Skip 1} | Remove-Item -Force`\
to remove extra files with the same hash. 


### Resolving issues
#### I imported an animation but nothing changed
Please ensure you selected the models armature that you're importing the animations onto before you import the animation.
#### I can't find batch imported animations 
Please go into the `Animation` tab in the top bar
1. For Bone animations, select the rig and change `Dope sheet` to `Action editor`.
2. For Shape key animations, select the mesh and change `Dope sheet` to `Shape key editor`.
3. For Material animations, I couldn't find a way so let me know if you find out how lol
#### I imported an animation but it throws an error containing `index out of range`
The animation you're importing is likely not for the model you imported.
#### I imported an animation but it looks weird / wrong
The animation you're importing is likely not for the model you imported.
#### I imported a material animation but doesn't do anything
Material animations only work for the new complex material setup. It will attempt to write animations for simple materials, but blender can't export material animations anyway.
#### Importing an animation crashes Blender or throws an error
Please ensure you selected the animation is for the model.\
If you can't resolve the issue, please contact me in the sega nn tools discord.
