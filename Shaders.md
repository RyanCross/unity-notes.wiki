# Shaders

The most basic 2D sprite shader (unlit).
1. Create a new unlit shader graph
2. Add a `MainTex` property with the reference `_MainTex`, when the material with this shader is applied to the sprite renderer this will grab the currently rendered sprite.
3. Now we need a `Sample Texture 2D` to pass along the sprite information to the main node.  Drag the MainTex node to the texture node. Then drag the RGB connector to base color connector. Make sure you also connect the alpha channels.
![](https://i.imgur.com/DSNIvOf.png)

