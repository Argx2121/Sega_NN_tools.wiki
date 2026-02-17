# DOCUMENTATION OF MODEL DATA

## About
NN has materials and textures assigned to each model, and the order and settings for those things may need to be adjusted.\
Please make sure you use the Override toggle on export if you assign any of these manually.
## How it works
The values are attached to the armature in object mode, and they are accessible in object mode in the item menu.\
There are also some functions that may be useful included :)

## Object variables
### Misc Data
- Assign Meshes to Bones - This is a function that guesses what bones meshes should be assigned to for their hide value
- Unhide Meshes from Bones - Unhides meshes hidden by the hide toggle on bones
- Frame Rate - Value set by animations to preserve data, as blender only supports one per scene frame rate, and objects may have different frame rates
### Material Data
- Get Materials - Populate the list of materials with materials from the model
- Material Count - Amount of materials
- List of Materials - The materials assigned
  - Material - A Material loaded in blender
  - Arrow up / down - Used to change the materials position in the list
### Texture Data
- Sync Textures - Using the indices in the materials mix nodes, set the textures in the materials to that texture in the list
- Get Textures - Populate the list of textures with textures from the model, assigning new indices
- Assign Texture Indices - Assign indices to the textures in the list (in the material)
- Copy Textures - Copy the texture list from another model
- Texture Count - Amount of textures
- List of Textures - The textures assigned
  - Texture - A Texture loaded in blender
  - Arrow up / down - Used to change the textures position in the list
  - Interpolation Min - Interpolation for the texture when it is far
  - Interpolation Mag - Interpolation for the texture when it is close