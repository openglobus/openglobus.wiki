# Layer abstraction

Layer is the base entity for visualizing geospatial and spatial data on a map. There are several types of layers, depending on the data the layer can render, for instance imagery data, vector data, 3d objects etc. Also, a layer could be base or overlay. There can be only one base layer on the map, and multiple overlays can be displayed at the same time. The layers are drawn in order corresponding to their `zIndex` value.

### XYZ

The most common layer type is `XYZ`. It is used in satellite imagery and openstreetmap sources etc. The source is a set of raster tiles. Main parameter is `url` address, has a template `{x},{y},{z}`, where x, y, z - are tile indexes. Tiles are displayed on the globe as a set of visible segments, each segment has its own tile index. For instance, if there are tiles for 5 zoom index (z - zoom), for `x:{0,1}` and `y:{3,4}` coordinates, so there will be loaded tiles `xyz:{[0,3,5],[0,4,5],[1,3,5],[1,4,5]}`, and template values will be replaced in the `url'  for each `{x}, {y}, {z}`.


### WMS

WMS layer loads tiles the same way, instead of indexes in uses segment bounds(extent). Main parameters for the layer are wms server url and layer name.

### Vector

Vector layer does not have an external source address. The vector layer is designed to display on the map geodetic polygons, lines, points specified in the geoJson format, labels - `labels`, markers - `billboards`, as well as three-dimensional objects such as `Polyline`, `Strip`, `Ray`, instantiated 3d objects `GeoObject`.

### KML

KML layer displays geodetic objects on the map.

### CanvasTiles

`CanvasTiles` works with tiles, the same way as `XYZ` do. The only difference is only the tile source is a function, where the tile image is rendered. The main parameter of the layer is `drawTile` function with two input parameters: `material` - current tile for drawing on the map, there are a lot of data inside such as, tile index, bounds, elevation data, current neighbor tiles etc., and `applyCallback` - function, where input parameter is an image, which  is going to be rendered in the tile.

### GeoImage, Geotexture2d, GeoVideo

Layers that allow to display a static image, video and webgl framebuffer on the map.

![image](https://user-images.githubusercontent.com/5452251/168899472-574befbc-a986-4b9f-9786-02a1d44c2c87.png)


# Tile structure

The globe consist of three areas.  The largest is central area, and two smaller ones at the poles. Each area is a quad tree, the tree nodes stores geodetic projection of tile of the area, raster tile image, cartesian coordinates of the segment mesh displaying in 3d space, geodetic bounds (`extent`), tile index (`tileX`, `tileY`, `tileZoom`) etc. `Node` class describes quad dree node. `Node` includes tile data which are defined in `Segment` class instance. Segment stores `Slice` object, which includes imagery data in `Material` instance.
Central area segments have EPSG:3857(Web Mercator) projection, segments at the poles have EPSG:4326 projection. The picture shows the indexing of the grid of tiles, for a zoom level of two, `tileZoom = 2`, so grid size is `2^tileZoom = 4`. The `x,y` tile coordinate corresponds to the index of the grid cell in which it is stored, the zoom in this case is equal two.

![image](https://user-images.githubusercontent.com/5452251/168899616-79c3fddd-0405-43c7-a05b-d2ac4a177892.png)


# Material pipeline

This picture shows the tile rendering process:

### Planet.collectRenderNodes

This function makes visible Nodes(quadtree) selection for rendering. Only segments in camera view are selected.

### Planet.renderScreenNodesPASS

After nodes selection is done, there is a loop for rendering each visible collected segment. Calling `Segment.screenRendering`.

### Segment.screenRendering

This step initializes the webgl buffers(if they haven't already been done), queries for loading terrain data, creates slices of materials for loading tiles.

### Slice.append

An intermediate step where segment binds with a layer for further processing such as loading, rendering etc.

### Layer.applyMaterial

Important step where tile is initilizing for further processing. Loads material or calls for Layer.loadMaterial if the material is not loaded yet, and temporarily applies the ready material of the parent node in its place.

### Layer.loadMaterial

Loading of material, image, or calling `drawTile` function for `CanvasTile` layer.

### draw tile

In `CanvasTile` always calling `drawTile` function for creating custom image for a tile such as heatmap data, or drawing image with palette etc.

### Material.applyImage

Creates texture for rendering with webgl. After this step, the texture will be displayed on the segment.

![image](https://user-images.githubusercontent.com/5452251/168899680-878f46ab-d9a9-433b-bed2-a7b685cc5a9a.png)


# Tile drawing

The last picture shows how to handle an image drawing, and to apply the image to the material. In the CanvasLayer instance constructor we set drawTile callback, whereas inside the function we are going to draw a tile texture. First, we create canvas for the texture, second we check the tile segment area where `isPole `- means that current tile from pole area, and we need it to be false. Then we draw the canvas and finally make `applyCanvas` in the end. In the right picture you can see a tile we want to draw small red point in the center of the area. Tile segment has bounds(in openglobus it names as extent) - central area extent coordinates as we know from above in Web Mercator coordinates - so if we place red point right in the center of the tile, obviously that the geographic coordinates of the point will be 'obviously' the same center point inside the extent.

Tile segment has bounds(in openglobus it names as extent) - central area extent coordinates as we know from above in Web Mercator coordinates - so if we place red point right in the center of the tile

![image](https://user-images.githubusercontent.com/5452251/168899733-831ef823-5e3b-45cc-96e3-0e626e034a4e.png)

For instance, you need to get to the coordinates of the pixel inside 256x256 image size, it's simple if know geodetic bounds coordinates of the tile. You can easily get segment tile coordinates with `material.segment.getExtent()` function. For central area you will get Web Mercator bounds coordinates, now it is easy to get the center point coordinate and find its image coordinates, doesn't it?:) The same way you could get bounds for pole areas, they are in degrees longitude latitude coordinates. You could check if the material belongs to pole area with `material.segment.isPole` property.

Example: http://openglobus.org/examples/canvasTiles/canvasTiles.html


https://www.msn.com/en-us/weather/maps?type=temperature&3d=1
