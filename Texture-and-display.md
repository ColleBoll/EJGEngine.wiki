# What is a Texture?
In this engine a texture is mainly the same as everywhere else. The Texture class is almost only used for registering.
You have for example a grass.png (16x16) pixel art image. You want to display it on your panel you created.
Using the texture class you can bind the image to a texture so the engine knows what to do with the image. You register the Texture to a TextureRenderer. At default, all texturerenderers use a `16x16` render system. You can change this by regestering a new TextureRenderer with changed properties. <br><br>

## Adding a Default TextureRenderer
If you want to register a Texture, you also must register a TextureRenderer. The `TextureRenderer` contains al the needed methods and properties to display textures on the screen, so you do not have to write it your self :) . <br>
But, if you want to control how things are displayed you can change some properties like, in how many pixels (width and height) the images are rendered. <br><br>

> [!NOTE]
> I assume that you have followed previous tutorials so you have your own working panel.
 
**Go to the `register()` method within your Main class**:
```java
getRenderers().registerNewRenderer(new TextureRenderer("default", this));
```
We call it default because we want the engine to use this texture renderer as default. <br>
You can call it something else if you want to have multiple renderers with other properties. <br>
`this` is referencing to the Main class. It automatically uses the setted Tile Size (default 16).

**Setting custom render width and height**:
```java
getRenderers().registerNewRenderer(new TextureRenderer("default", 8, 8));
```
<br><br>

## Creating and registering Textures.
Now we have a TextureRenderer, we can register Textures to it. We do this because we want the ability to reuse textures. So if we want for example render **1000** of the same textures. Our RAM is not loading 1000 of the same Textures and rendering it one by one, but instead we register 1 Texture and say to the TextureRenderer "I want to render that texture 1000 times!" <br><br>

> [!TIP]
> I use a 16x16 grass.png image in the resources of my project. I recommend to put your image in the same directory.

**We do this in the same method ( `register()` ) as registering a TextureRenderer.**
```java
getRenderers().getTextureRenderer("default").registerTexture(new Texture("/grass.png", 1));
```
`1` indicates the ID we give the texture. So in this example we register grass.png with the ID = 1 .<br>
If we want to register a second image at the same renderer we give it a different ID.

## Displaying Textures