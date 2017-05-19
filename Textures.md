## 1. Constructor 
### Create Texture
    var texture = graphicsDevice.createTexture({
      src: "assets/textures/char.png",
      mipmaps: true,
      onload: function (texture)
      {
        if (texture)
        {
        sprite.setTexture(texture);
        sprite.setTextureRectangle([0, 0, texture.width, texture.height]);
        }
      }
    });
***
## 2.Properties 

### GET properties

texture.name;  
texture.id;  
texture.width;  
texture.height;  
texture.depth;  
texture.format;  
texture.cubemap;  
texture.mipmaps;  
texture.renderable;  
texture.dynamic;  
***

## 3.Methods

### Set data

> //set the data post-creation for a 2x2 texture of depth 1 and format 'R8G8B8A8'

    texture.setData([255, 0, 0, 255,
                 0, 255, 0, 255,
                 0, 255, 0, 255,
                 0, 0, 255, 255]);

> //When Typed Arrays are available, the following is also valid

    texture.setData(new Uint8Array([255, 0, 0, 255,
                 0, 255, 0, 255,
                 0, 255, 0, 255,
                 0, 0, 255, 255]);

> // To only update a region of the texture

    texture.setData(pixelData, face, level, x, y, width, height);


### Destroy

texture.destroy();
