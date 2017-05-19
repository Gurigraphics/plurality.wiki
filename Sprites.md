## 1. Constructor 
### Create Sprite

    var sprite = Draw2DSprite.create({
      width: 100,
      height: 100,
      x: graphicsDevice.width / 2,
      y: graphicsDevice.height / 2,
    });
***
## 2.Properties 

### Position X

sprite.x;      // get x method

sprite.x = 10; // set x method

### Position Y

sprite.y;       // get y method

sprite.y = 10;  // set y method

### Rotation

sprite.rotation; // get rotation method

sprite.rotation = Math.PI; // set rotation method
***

## 3.Methods

### Sprite GET

sprite.getHeight();  
sprite.getWidth();  
sprite.getColor();  
sprite.getOrigin();  
sprite.getScale();  
sprite.getShear();  
sprite.getTexture();  
sprite.getTextureRectangle();  

### Sprite SET

sprite.setHeight(height);  
sprite.setWidth(width);  
sprite.setColor([r, g, b, a]);  
sprite.setOrigin([originX, originY]);  
sprite.setScale([scaleX, scaleY]);  
sprite.setShear([shearX, shearY]);  
sprite.setTexture(texture);  
sprite.setTextureRectangle([u1, v1, u2, v2]);  
