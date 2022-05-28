# Layer abstraction

Layer is the base entity for visualizing geospatial and spatial data on a map. There are several types of layers, depending on the data the layer can render, for instance imagery data, vector data, 3d objects etc. Also, a layer could be base or overlay. There can be only one base layer on the map, and multiple overlays can be displayed at the same time. The layers are drawn in order corresponding to their `zIndex` value.

### XYZ

The most common layer type is `XYZ`. It used in satellite imagery and openstreetmap sources etc. The source is a set of raster tiles. Main parameter is `url` addres, has a template `{x},{y},{z}`, where x, y, z - are tile indexes. Tiles are displayed on the globe as a set of visible segments, each segment has its own tile index. For instance, there are tiles for 5 zoom index (z - zoom), for `x:{0,1}` and `y:{3,4}` coordinates, so there will be loaded tiles `xyz:{[0,3,5],[0,4,5],[1,3,5],[1,4,5]}`, and template values will be replaced in the `url'  for each `{x}, {y}, {z}`.


### WMS

WMS layer loads tiles the same way, instead of indexes in uses segment bounds(extent). Main parameters for the layer are wms server url and layer name.

### Vector

Vector layer does not have an external source address. The vector layer is designed to display on the map geodetic polygons, lines, points specified in the geoJson format, labels - `labels`, markers - `billboards`, as well as three-dimensional objects such as `Polyline`, `Strip`, `Ray`, instantiated 3d objects `GeoObject`.

### KML

KML layer provides displaying geodetic objects on the map.

### CanvasTiles
The same way as `XYZ` do, `CanvasTiles` renders с такими-же тайлами, только в этом случае, источником является функция, которая позволяет изобразить собственную картинку (например нарисованное при помощи HTML5 canvas) в тайле, который в данный момент находится на экране. Параметром этого слоя задающим эту функцию является `drawTile`, где `material `- текущий тайл, который изображен на экране, который несет в себе такие полезные свойства, географические границы тайла(`segment`), индексы `x,y,z`. `applyCallback `- функция, входным параметром которой является изображение, которое будет изображено в этом тайле.

The same way as `XYZ` do, `CanvasTiles` works with tiles, the difference is only the tile source is a function, where the tile image is rendered. The main parameter of the layer is `drawTile` function, there are two input parameters: `material` - current tile for drawing on the map, there are a lot of data inside such as, tile index, bounds, elevation data, current neighbor tiles etc., and `applyCallback` - function, where input parameter is an image, which  is going to be rendered in the tile.

### GeoImage, Geotexture2d, GeoVideo
Слои которые позволяют изображать на карте статическое изображение, видео и фреймбуффер webgl. Про них будет рассказано отдельно.

![image](https://user-images.githubusercontent.com/5452251/168899472-574befbc-a986-4b9f-9786-02a1d44c2c87.png)


# Tile structure

Карта глобуса(Земля) состоит из трех областей, самая большая центральная, и две поменьше на полюсах. Каждая область представяет из себя квадродерево, узлы(и листья) хранят тип географической проекции тайла (`proj`), растровое изображение, координаты вершин для отображения в трехмерном пространстве, географические границы (`extent`), координаты тайла (`tileX`, `tileY`, `tileZoom`) и т.д. Узел квалродерева описывает класс `Node`, который в свою очередь инкапсулирует данные тайла которые описаны в классе `Segment`. Сегмент в свою очередь хранит объекты типа `Slice `, в котором хранятся растровые данные тайла - класс `Material`. 
Сегменты центральной части имеют проекцию EPSG:3857(Web Mercator), сегменты на полюсах имеют проекцию EPSG:4326. На кртинке изображена индексация сетки тайлов, для уровня zoom равного двум, т.е. глубина `tileZoom` хранения этого квадродерева равна двум, соответственно размер сетки по горизонтали и вертикали равны `2^tileZoom = 4`. Координата тайла `x,y` соответствует индексу ячейки сетки в которой он хранится, глубина z в данном случае равна двум.

![image](https://user-images.githubusercontent.com/5452251/168899616-79c3fddd-0405-43c7-a05b-d2ac4a177892.png)


# Material pipeline

На этой картинке, изображен процесс рендеринга тайлов

### Planet.collectRenderNodes
На этапе выполнения этой функции происходит выборка узлов(Nodes) квадродерева, для отрисовки. В выборку попадают только те узлы дерева, сегменты которого попадают в видимость камеры обзора.

### Planet.renderScreenNodesPASS
После того как была сделана выборка сегментов для отрисовки, в цикле происходит рендеринг выбранных сегментов. Вызывается `Segment.screenRendering`.

### Segment.screenRendering
Здесь происходит инициализация буфферов текущего сегмента для отрисовки webgl(если они еще не была сделана), запрос на загрузку рельефа, формирование Slices для загрузки материалов(текстур для тайлов).

### Slice.append
Промежуточная стадия привязки сегмента со слоем для дальнейшей обработки материала т.к. загрузка, отрисовка и т.д.

### Layer.applyMaterial
Здесь происходит инициализация тайла для дальнейшей обработки, например если материал не загружен, то вызывается Layer.loadMaterial, а на его место временно применяется гоотовый материал родительского узла.

### Layer.loadMaterial
Загрузка материала, растра, или вызов функции `drawTile` для слоев `CanvasTile`.

### draw tile
Это абстрактный этап, на котором может быть выполнена любая обработка материала, например раскраска по заданной палитре готового изображения, или создание нового изображения по каким-то загрженным данным т.д.

### Material.applyImage
Создает текстуру в памяти для отрисовки в webgl. После этого шага, текстура будет отображаться на тайле.

![image](https://user-images.githubusercontent.com/5452251/168899680-878f46ab-d9a9-433b-bed2-a7b685cc5a9a.png)


# Tile drawing

The last picture shows how to handle an image drawing, and to apply the image to the material. In the CanvasLayer instance constructor we set drawTile callback, where inside the function we are going to draw a tile texture. First, we create canvas for the texture, second we check the tile segment area where `isPole `- means that current tile from pole area, and we need it to be false. Then we draw the canvas and finally make `applyCanvas` in the end. In the right picture you can see a tile we want to draw small red point in the center of the area. Tile segment has bounds(in openglobus it names as extent), central area extent coordinates as we know from above in Web Mercator coordinates, so if we place red point right in the center of the tile, obviously that the geographic coordinates of the point will be the same center point inside the extent.

![image](https://user-images.githubusercontent.com/5452251/168899733-831ef823-5e3b-45cc-96e3-0e626e034a4e.png)

Example: http://openglobus.org/examples/canvasTiles/canvasTiles.html


https://www.msn.com/en-us/weather/maps?type=temperature&3d=1
