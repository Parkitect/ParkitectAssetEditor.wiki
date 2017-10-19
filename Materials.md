We've shipped four materials with the asset editor. These materials are special treated by the game. The materials are:

* Diffuse
* Specular
* CustomColorsDiffuse
* CustomColorsSpecular

These materials all have the same texture, the 256 palette, and are used by most objects in Parkitect. Because of that the GPU can use one texture for almost all objects. **We also can guarantee that if you use these materials your assets will keep rendering properly in future game updates (ie. no pink rendered models). If you roll your own materials they may stop working in the future and you have to update your asset pack. That's why we strongly encourage you to use our materials.**

As the name gives away we have diffuse, specular and custom color variant materials. 

Custom coloring
------
In the bottom right of the 256 palette you see 4 special colors. Those are the colors that will be recolored in-game. The pixels are in the following order:

    Indigo, Blue,
    Green, Red

    Color 4 Color 3
    Color 2 Color 1

