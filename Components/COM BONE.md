# DOCUMENTATION OF BONE DATA

## About
NN's bones have additional data tied to them other than just the bone, with much of that data being unused for games. They store the actual bones matrix, a pose (used for animations), rendering data, and some bone specific settings.
Bones have a "user" value, that can store an additional float or int to the bone.
## How it works
The values are attached to blender bones in pose mode, and they are accessible in pose mode in the item menu.\
Most of the functions of the bones can't be recreated in blender.\
Bones in the bone collection "Null_Bones" are unused / have no mesh influence.

## Bone variables
### User
- User type - User as an Int - Sets the user type to be an int
- User type - User as a Float - Sets the user type to be a float
- User Int - Int value
- User Float - Float value
### Location / Rotation / Scale
Please note that nn only supports these three rotation orders, it doesn't have quaternion. All these forms of euler are prone to euler lock.\
The models animations are imported as quaternion in blender, but this value is important to keep correct to the game the model is from.
- Euler Order - XYZ Euler
- Euler Order - XZY Euler
- Euler Order - ZXY Euler
- Reset scale x - Don't inherit the parent bones x scale
- Reset scale y - Don't inherit the parent bones y scale
- Reset scale z - Don't inherit the parent bones z scale
- Inherit pos only - Only inherit the parent position
### Render Data
NN allows you to tie meshes to bones, so you can "hide" a bone to hide all the meshes tied to that bone. Used in hardware where it's more efficient to hide hand meshes over animating a hands fingers, for example.
Please make sure you use the Override Bone mesh visibility toggle on export if you assign meshes manually.
- Set Bone Visibility - A blender function to assign selected meshes to a selected bone. Select your bone, and then select the meshes you want to assign to this bone, then click on the "Set Bone Visibility" function
- Hide bone - Hide the meshes assigned to this bone
- Mesh count - Amount of meshes assigned to this bone
- List of Meshes - The meshes assigned
  - Mesh - A Mesh loaded in blender
### Ik Data
This data basically isn't used for any games.
- IK Effector - Bone for the ik to seek
- IK Prefer rot -z - If it should prefer -z rotation
- IK 1 Bone joint 1 - First bone in a one bone chain
- IK 2 Bones joint 1 - First bone in a two bone chain
- IK 2 Bones joint 2 - Second bone in a two bone chain
- Use xsikk - Use a newer system for ik
- IK 1 Bone Root - Root for a 1 bone chain
- IK 2 Bone Root - Root for a 2 bone chain