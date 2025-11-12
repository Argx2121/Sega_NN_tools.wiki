# GUIDE FOR EXPORTING MODELS FROM BLENDER

## Requirements
[Blender 4.1.1](https://download.blender.org/release/Blender4.1/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)

## Useful Resources
[Generic sonic riders guide with infomation on file extracting and packing](https://sewer56.dev/SonicRiders.Index/guides/custom-models.html)


## Usage
### Importing Models
If you are replacing an existing model, you will want the original model for its rig. You can obtain it by:\
Opening the 3d view side menu by pressing `N` on your keyboard while in 3d view.\
Selecting the NN Tools tab on the side menu, and under `Import` selecting `Model *.no`\
Finding the games model and importing it. You will want to ensure you have the `game` the model is from selected, `Simple materials` off.\
You may need the bones and the materials of the games model, so don't delete the meshes and just keep the rig around.

### Adjusting the rig
As you are replacing a different model with your own, you will want to keep the bones in similar positions to the games model.\
If you differ from the original model too much and haven't replaced the games animations, your character may end up looking funky!

Clone the original models rig with `SHIFT + D, rightmouse button`\
Parent the rig to your characters meshes by:\
Selecting all your meshes, and then `SHIFT + leftmouse button` the cloned rig.\
Press `CTRL + P` to parent them. Choose the `Armature Deform: With Empty Groups` option.\
Do not use automatic weights as there can be a lot of bones.

Feel free to adjust the bones positions, ensuring you move the whole bone, not just the tail or head.\
You can do this in `EDIT MODE` on the rig, just try to make sure you don't move the bones too far.

### Assigning weights
GNO: up to 255 bones per vertex\
XNO - riders: up 4 bones per triangle, up to 4 bones per vert, and up to 4 bones per mesh\
Illegal example:
vert1: bone1, bone2, v2: bone1, bone3, bone4, v3: bone1, bone2, bone4, bone5, bone6
This will not work as for this triangle there are 6 different bones assigned to this triangle, and v3 has 5 bones assigned.\
XNO - sonic 06: up to 4 bones per vert

Model prep will try to split your meshes to these requirements, and will warn you if they can't be met.\
If Model prep returns an error, the model will not export correctly and may crash your console.

Please follow a YouTube guide on how to weight a 3d model in blender.

### Setting up materials
Open the Shading tab on the top bar to allow you to look at shaders.\
Select a mesh of your models. In the area below your model, you will see that meshes material set up.\
You will have to adjust every material your model uses to use a set up NN can use.\
If you want to export your model you will have to use a particular node set up.\
If you want your model to have transparency please use blenders provided blend mode available in the properies tab under materials on the right side of your screen, please don't use hashed.\
Backface culling is also set there, it defaults to off for blender, but for most use cases you will want it on.

In the material viewport, in the topbar, select the add menu, and under `NN Setup` select your format.\
Adjust the settings to match what textures you already have or plan to add.\
After you spawn in the nodes, set the image texture nodes to have your textures. The nodes should be labeled with the texture type.\
From here on all the node values should be self-explanatory.

The specular node is required to render the specular shading, due to limitations. If you don't want to have a specular image take an image slot, simply do not attach an image to it.\
Please ensure the specular node is connected to init, if you so choose to use specular.

##### Restrictions
If an imported model looks funky, this is likely due to a user value that overwrites the stored setup.\
This was implemented in NN because the stored data cannot express that arrangement.\
If you want to achieve the same look at that games model, copy the material node set up they used and change the textures to your own.

GNO only supports having 4 textures at most.\
If the first images mixing mode is subtract, you have a maximum of 3 textures due to limitations.\
This does not apply if there is a subtract node and it is NOT the first image.\
XNO also only supports having 4 textures at most.\
If the specular node does not have an image attached, the multiplier and apply shading values cannot be used.

##### Custom arrangements
You can make your own arrangements, and not just use the preset ones assuming you meet the requirements.\
Ensure you have image 1's colour connecting to the mix nodes colour 1 and the images alpha connecting to alpha 1. Likewise for image two.\
If you have these inputs incorrect the material may render differently in blender than in the game.\
If you are going to add an extra image to the chain, ensure it has:\
A NN mixing node, an image texture node, a NN vector node, and a UV map node.\
These can be obtained by duplicating existing nodes, or obtaining them from the add menu (there is a NN section).\
The UV input node is not required for reflection maps.\
There are a few different image blending types to check out, and the images are done in sequence, meaning that depending on the order things will render differently.\
So Multiply > Add > Specular will look different to Specular > Multiply > Add.\
You are not limited to just one of each mixing node, so you can hypothetically have:\
Mix > Mix > Mix > Mix or Specular > Specular > Specular > Specular or even Subtract > Subtract > Subtract (as having subtract in the first slot counts as 2 images)

#### Other advanced things:
Use shading init on the mix nodes is used to add the calculated shading back. It isn't normally necessary to be used.\
The advanced settings should only be used by those who understand them, as there is no representation in blender of what they do.\
Your usage of user will most likely be to copy an arrangement that an existing model had. If you fail to copy the original models arrangement sufficiently, you may crash your game. Please do not play with this value.

### Model Finalisation and Exporting
Apply any modifiers you may have added (excluding armature) and run the prepare model function.\
You can do so by:\
Selecting a mesh on your custom model, opening the NN tab on blenders side menu, and under `Export` selecting `Prepare model`.\
Ensure you save before you run this, as it is destructive and changes your model, as well as making sure you select the game your model is from.

After preparing the model, you can export it by selecting a mesh and choosing `Model .*no` underneath the `Prepare model` function.\
Ensure you select the right format and game, as well any other settings you may want to change.
