# Map Tiles
To prototype the map we will be working with individual tiles. The goal is to minimize the amount of effort needed at any one time.

## Scale
The map scale is roughly 1:1500 (though in local areas it can vary significantly). 

Each map tile is approximately 21.95cm by 35.7 cm

Each tile thus covers a 329.25m by 535.5m area (176,313 square meters, or .176 square km). 

Ingame rectangles that hold map textures should thus be 32925 wide along the y-axis and 53550 deep along the x-axis.
