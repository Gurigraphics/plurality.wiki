# Code Structure 

### HTML
    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
    <html>
### Head
    <head>
    <title>Plurality Engine</title>
    <meta http-equiv="Content-Type" content="text/html;charset=utf-8" >
    <style type="text/css">
    html, body, div, span, object, iframe, h1, h2, p, a, img, ul, li, fieldset, form, label, legend, table, thead, tbody, 
    tfoot, tr, th, td {
      border: 0;    
      margin: 0;
      outline: 0;
      padding: 0;
      vertical-align: baseline;
    }
    </style>
    <link rel="shortcut icon" href="img/favicon.ico">
    </head>
### Body
    <body>
    <canvas id="canvas" width="640px" height="480px"/>
    <script src="js/plurality.min.js"></script>

### Script
    <script type="text/javascript">

### PluralityEngine create
    PluralityEngine = WebGLPluralityEngine.create({
      canvas: document.getElementById("canvas")
    });

### GraphicsDevice create
    var graphicsDevice = TurbulenzEngine.createGraphicsDevice({});

### Draw2D create
    var draw2D = Draw2D.create({
      graphicsDevice: graphicsDevice
    });

### Sprite create
    var sprite = Draw2DSprite.create({
      width: 100,
      height: 100,
      x: graphicsDevice.width / 2,
      y: graphicsDevice.height / 2,  
    });

### Texture create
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

### Update function
    function update() {
      if (graphicsDevice.beginFrame()) // init graphicsDevice in this frame
      {
        graphicsDevice.clear(bgColor, 1.0); // clear screen  

        draw2D.begin('alpha');      // init draw2D with alpha mode
        draw2D.drawSprite(sprite);  // draw sprite
        draw2D.end();               // end draw2D

        graphicsDevice.endFrame(); // end graphicsDevice in this frame
      }
    }

### Setinterval
    PluralityEngine.setInterval(update, 1000 / 60); // execute 60fps

## HTML
    </script>
    </body>
    </html>