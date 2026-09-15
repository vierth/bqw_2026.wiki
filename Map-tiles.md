# Map Tiles
To prototype the map we will be working with individual tiles. The goal is to minimize the amount of effort needed at any one time.

## Layout/naming conventions
The 2009 edition of the map divides the tiles into three areas: East, Middle, and West. The map is laid out in rows from north to south and read from right to left. So each tile is named based on its row, area, and the place within that space.
1E8 is the 8th tile on the east side of the first row.

The images are labels 1E8.jpg, 7M4.jpg, etc. When creating tiles, textures, and materials be sure to follow this convention.

## Scale
The map scale is roughly 1:1500 (though in local areas it can vary significantly). 

Each map tile is approximately 21.95cm by 35.7 cm

Each tile thus covers a 329.25m by 535.5m area (176,313 square meters, or .176 square km). 

## Creating an in game map tile
In the modeling tool create a rectangle that is 32925 units wide (cm are the in-game units) and 53550 cm deep. If you are creating the rectangle in a fresh level just set the origin to 0, 0 and click "accept" on the create rectangle dialogue in the viewport.

By default when you add a material it will be stretched and rotated so make sure while you are in the modeling mode click the ... More button and select UVs. There will be a button that says "Project UVs." In the UV Project menu select "Project Type" as "Plane" and in UV Transform set the rotation to 90.0. This will ensure the material displays properly. Click "accept" when you are done.

To ensure the map tile saves properly, you will need to the go into the Actor menu on the top of the Unreal Editor Window and select "Convert Rectangle to Static Mesh."

