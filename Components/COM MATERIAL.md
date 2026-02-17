# DOCUMENTATION OF MATERIAL DATA

## About
NN was originally designed for Fixed Function Pipeline graphic engines (e.g. ps2, gamecube), as such, the materials store data in that way.
For games that needed more complicated set-ups (for shaders, or other data that cannot be properly represented in the material data for model file), the developers had to find a way around it.
For game consoles that don't have the ability to use shaders, this ended up being using the "user" value, and the "callback" boolean on the material, and for shader based consoles, they could specify a shader to use.
These functions allowed the data in the model to be fed into a different function, to allow for a different look, unfortunately meaning the data stored in the file will be an inaccurate representation of what's in game. 

For each Material Node, the most common values will be described. Not all Nodes will have every input, as no console supports everything.\
"Advanced" values won't be explained as they are quite technical and aren't useful to the majority of people.

Materials aren't a 1 to 1 recreation, due to Blender having a more pbr shading setup. It's recommended to view the materials in the "Rendered" Viewport shading, with a light, as Blenders Studio light can be quite excessive.

## How it works
The Shader init node calculates the majority of the shading, and initialises the specular. The textures are then mixed with the calculated shading, using the MixRGB node, and the vector data (e.g. uv map) is set with the Vector node. Specular shading is finalised with the Specular node, and finally fed into the Shader node to apply alpha.\
For each material, a shader init, shader, and specular node are required, unfortunately not all functions of the nodes can be replicated in blender.\
Unfortunately you can only mix in textures, not colors, and you have to do both color and alpha.

## Nodes
### *NO Shader init
This node does the majority of shading calculations.

INPUTS:
- Unshaded - if the material should not use shading. If on, only the Material Color / Alpha, Vertex Color / Alpha, and Normal Map will be used
- Use Specular - if the material should use specular as part of shading calculations. If off, the Specular inputs will be ignored
- Material Color - Base color for the material
- Material Alpha - Alpha of the material
- Ambient Color - Ambient is added onto the initial shading. Ambient is used to add environmental lighting
- Specular Color - A Color to apply to the calculated specular. Specular helps define a materials "shininess"
- Emission - Added after all shading is done. Emission can be used to get something similar to the unshaded look, without sacrificing shading entirely
- Specular Level - Power of Specular
- Specular Gloss - Spread of Specular
- Vertex Color - Color from the vertices
- Vertex Alpha - Alpha from the vertices
- Normal map - Normal data from a texture

OUTPUTS:
- Diffuse Color - The calculated Color
- Diffuse Alpha - The calculated Alpha
- Specular - The calculated Specular
- Shading - The calculated Color, but on a separate output as images need can to have it as an input

### *NO Specular
This node finishes the specular calculations. You only need to use color/alpha 2 if you have a specular image.
INPUTS:
- Blend - Specular - Multiply color 2 and calculated specular, add color 1 to that value. Mix between alpha 1 and alpha 2 by alpha 2
- Blend - Specular - Multiply color 2 and calculated specular, add color 1 to that value. Multiply alpha 1 and alpha 2
- Mix-in Shading - If you want to multiply the shading in
- Image index - Index of the image in the texture list
- Callback - call a function to apply on this texture
- Color 1 - Original Color
- Alpha 1 - Original Alpha
- Color 2 - Color from the texture to mix in, not required
- Alpha 2 - Alpha from the texture to mix in, not required
- Specular - Specular calculated from the init shader
- Factor - How much to mix between color/alpha 1 and color/alpha 2. Please note this tends to not be implemented properly in games

OUTPUTS:
- Color - The calculated Color
- Alpha - The calculated Alpha

### *NO Shader
This node merges the separate color and alpha values and makes the transparent parts of the material transparent.

INPUTS:
- Backface Culling - If the backsides of the faces should not be rendered. Changing this value changes blenders material input of the same name
- Blend Mode - Opaque - solid
- Blend Mode - Alpha Blend - transparent
- Blend Mode - Alpha Clip - when the textures alpha is low enough don't render, elsewhere render as opaque. Changing this value changes blenders material input of the same name 
- Disable Fog - Don't apply fog to this material. Might not be implemented in all games. Not shown in blender
- Callback - Have a look at this material after it's been initialised. Used when a game needs to use "User" to override material data. Not shown in blender
- Hide - Render nothing. Implemented in blender, but you need to not be in "Opaque" blending to see it
- User - just a number, used to identify what function to apply to the material

OUTPUTS:
- BSDF - Shader output for the Material output node

### *NO MixRGB
This node mixes between two sets of colors/alphas (the 2nd set is an image)

INPUTS:
- Blend - Multiply - Multiply color 1 and color 2. Multiply alpha 1 and alpha 2. 
- Blend - Decal - Mix between color 1 and color 2 by alpha 2. final alpha is alpha 1
- Blend - Replace - Use color 2 and alpha, discarding the previous nodes. Can be used in conjunction with Mix-in Shading to reapply removed shading
- Blend - Blend - Subtract color 2 from 1, multiply that by color 1, add color 2 to that. Multiply alpha 1 and alpha 2
- Blend - Pass Color - Do nothing, don't mix with color/alpha 2 at all
- Blend - Alpha Texture - Alpha for the next texture. Not shown in blender (can't implement)
- Blend - Decal 2 - Mix between color 1 and color 2 by alpha 2. mix between alpha 1 and alpha 2 by alpha 2
- Blend - Subtract - Subtract alpha 2 from color 2, and then subtract that from color 1. final alpha is alpha 1
- Blend - Add - Add color 1 and color 2. Add alpha 1 and alpha 2
- Mix-in Shading - If you want to multiply the shading in
- Image index - Index of the image in the texture list
- Callback - call a function to apply on this texture
- Color 1 - Original Color
- Alpha 1 - Original Alpha
- Color 2 - Color from the texture to mix in
- Alpha 2 - Alpha from the texture to mix in
- Factor - How much to mix between color/alpha 1 and color/alpha 2. Please note this tends to not be implemented properly in games

OUTPUTS:
- Color - The calculated Color
- Alpha - The calculated Alpha

### *NO Vector
This node provides a vector input for a texture node.

INPUTS:
- Transform Mode - UV - Use the Uv co-ordinates of the mesh as the texture vector
- Transform Mode - Normal - Use the normals to make it look like a reflection on the mesh
- Transform Mode - Position - Use the models position in 3d space as the texture vector
- U Wrapping - Clamp U - Clamp the u from 0 to 1. Anything out of that range will be 0 or 1
- U Wrapping - Repeat U - Repeat the texture on the u axis
- U Wrapping - Mirror U - Mirror the texture on the u axis
- V Wrapping - Clamp V - Clamp the v from 0 to 1. Anything out of that range will be 0 or 1
- V Wrapping - Repeat V - Repeat the texture on the v axis
- V Wrapping - Mirror V - Mirror the texture on the v axis
- LOD Bias - What MipMap to have a bias towards
- Max MipMap Level - Maximum level a MipMap can be
- Custom Interpolation - Use a custom filter instead of the one defined elsewhere in the file
- UV Map - Input for Blenders UV map Node
- UV Offset - Values to Move the Uvs by
- UV Rotation - Values to Rotate the Uvs by
- UV Scale - Values to Scale the Uvs by
- Normal Map - Normal data from a texture

OUTPUTS:
- Image Vector - Output for a texture node
