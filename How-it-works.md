## Introduction

Just imagine, you know nothing, and the only thing you have is a dream. The dream is to make something fun, beautiful, and real, where would you like to travel all your life. Then, you realized that you have only math, a pen and paper, and a nice PC or laptop. The pages above help you to raise the sails of your intentions and move you towards your dreams. Check it out!

https://webglfundamentals.org/webgl/lessons/webgl-fundamentals.html

https://www.youtube.com/c/SketchpunkLabs/videos

http://learnwebgl.brown37.net/

## Meanwhile

Let me depict shortly a whole structure of openglobus engine.

### 3D projection, Triangulation, and geodetic coordinates ECEF translation

Let's say you are in the XYZ coordinate equal to (0,0,1), and looking at the center of a planet, then the three-dimensional coordinate system for you is determined by X, Y, and Z coordinates where the Z axis is the axis directed towards you, X-axis is to the right and Y-axis is up. This system is also known as the [right-handed coordinate system](https://en.wikipedia.org/wiki/Right-hand_rule#:~:text=Coordinates%20are%20usually%20right%2Dhanded,the%20system%20is%20counter%2Dclockwise).

![image](https://user-images.githubusercontent.com/5452251/188640703-b32f6a97-f1eb-4e79-b399-1354876be3b3.png)


Actually, the globe - a map, is a plane on which the surface of the earth is projected, and works with geographic coordinates only. In other words, we see a plane map in 3D space, that looks like a sphere. Geographic coordinates are input data for the globe rendering pipeline.
To transform geographic coordinates in three-dimensional, the transformation formula is used [geodetic to ECEF coordinates](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion), and in the code: [ellipsoid.lonLatToCartesian](https://github.com/openglobus/openglobus/blob/f1753607dbae3eac0d41e2fa8f971c0fd69f0126/src/og/ellipsoid/Ellipsoid.js#L315).

The globe works with flat rectangular maps. A map is defined by its projection, for instance, [Mercator Projection](https://en.wikipedia.org/wiki/Mercator_projection) - EPSG:3857 is the default map projection for globe maps, because it is widely used in many mapping services _(also the globe supports maps in EPSG:4326 projection)_. A flat rectangular map can be easily represented as a [quad-tree](https://en.wikipedia.org/wiki/Quadtree), that's why you can see the squares when the map is loading. Each of these squares is a [node of the quad-tree of the globe](https://github.com/openglobus/openglobus/blob/master/src/og/quadTree/Node.js).

A quadtree is also convenient to use when filtering invisible nodes; displays only visible nodes. 
Because we know the 3D coordinates of the node boundaries, which are represented by a bounding [sphere](https://github.com/openglobus/openglobus/blob/master/src/og/bv/Sphere.js) describing around the node, so we can determine whether the sphere (or node) falls into the scope of the observer's camera, the code is in the [Frustum](https://github.com/openglobus/openglobus/blob/a3f687a2077bec60b232307d3aa66fe768fdc05a/src/og/camera/Frustum.js#L266) module. [Frustum culling](https://en.wikipedia.org/wiki/Hidden_surface_determination#Viewing-frustum_culling) is the process of removing from the [rendering](https://en.wikipedia.org/wiki/Rendering_(computer_graphics)) process those objects that lie completely outside the viewing frustum. Rendering these objects would be a waste of resources since they are not directly visible.

### WebGL Handler, Renderer, RenderNode and Planet scene

WebGL **Handler** is a plain low-level WebGL API wrapper. The Handler is responsible for initializing the gl context, clearing and continuously rendering, calculating the time to process the frame, activating and deactivating WebGL extensions, initializing shaders, creating textures, buffers, etc. Handler is the base structure for working with WebGL API.

Here is a short introduction of the Handler:
```
webgl/Handler:

    canvas: HTMLCanvas
    gl: WebGLRenderingContext
    programs: ProgramController[]
    activeProgram: ProgramController
    framebufferStack: Stack<Framebuffer>

    static getContext(canvas: HTMLCanvas): WebGLRenderingContext
    static getExtension(gl: WebGLRenderingContext, name: string): A WebGL extension object
    ...

    initialize()
    ...

    createEmptyTexture_n(width: number, height: number, internalFormat: number): WebGLTexture
    createEmptyTexture_a(width: number, height: number, internalFormat: number): WebGLTexture
    createEmptyTexture_mm(width: number, height: number, internalFormat: number): WebGLTexture
    ...

    createTexture_a_webgl1(image: Image | HTMCanvas, internalFormat: number): : WebGLTexture
    createTexture_n_webgl1(image: Image | HTMCanvas, internalFormat: number): : WebGLTexture
    createTexture_l_webgl1(image: Image | HTMCanvas, internalFormat: number): : WebGLTexture
    ...

    addProgram(program: ProgramController, notActivate: bool): ProgramController
    removeProgram(name: string)

    createStreamArrayBuffer(itemSize: number, numItems: number, usage: GLUsage, bites = 4: number): WebGLBuffer
    setStreamArrayBuffer(buffer: WebGLBuffer, array: TypedArray, offset = 0: number): WebGLBuffer
    createArrayBuffer(array: TypedArray, itemSize: number, numItems: number, usage: GLUsage): WebGLBuffer
    createArrayBufferLength(size: number, usage: GLUsage): WebGLBuffer
    createElementArrayBuffer(array: TypedArray, itemSize: number, numItems: number, usage: GLUsage): WebGLBuffer
    ...

    isWebGl2(): bool

    setSize(w: number, h: number)
    set pixelRatio(pr: number)

    start()
    stop()
    destroy()
    setFrameCallback(callback: function)
```

**Renderer** is an engine, which uses the Handler and makes function calls to draw a picture on the screen. Also, the renderer handle pointer, keyboard, etc. events and dispatch internal engine state change events, which you can easily subscribe to with the renderer events interface. Inside the renderer initialized buffers for post-processing, surveillance cameras, scenes, and collections of entities are initialized (see below). The renderer includes a list of controls (plugins) and RenderNode scenes.

```
renderer/Renderer

...

```

**RenderNode** and **Planet**

Для более удобной работы с рендерером, существуют так называемые RenderNode. RenderNode - это сцена, объект сцены может быть активным, не активным, имеет виртуальный метод frame, который вызывается на каждом кадре аниции при работе рендерера. RenderNode может содержать в себе дочерние объекты класса RenderNode. Класс Planet, так-же является наследником класса RenderNode, он описывает сцену для визуализации и работы в виде трехмерной планеты, в данном случае Землей.

For more convenient work with the renderer, there is an object of RenderNode. RenderNode - is a scene, an object which cold be active, inactive, it has virtual method `frame`, which called on every animation frame when the renderer is running.

Например, мы хотим добавить сцену, в которой проирсходит отображение движения воздушного траффика. Лучше выделить эту сцену в отдельный объект, унаследованный от RenderNode и затем добавить эту сцену в родительскую сцену Planet. Еще пример можно найти в реализации конрола [Ruler](https://github.com/openglobus/openglobus/tree/master/src/og/control/ruler), в котором сценой служит объект в котором происходит отрисовка линейки, подписей, обработка нажатий и пепермещений мыши и т.д. Таким образом работать с выделенными сценами(RenderNode) гораздо удобнее.

картинка

Openglobus QuadTree ...

В базовом варианте сцена Planet включает в себя три квадро дерева, два на полюсах, и одно "большое" квадродерево описывающее область проекции веб-меркатора. Корневой узел этого квадродерева охватывает всю область веб меркатора, границы которого заданы от **x=-20037508.34**, **y=-20037508.34** до **x=20037508.34**, **y=20037508.34** в координатах меркатора, так-же это является нулевым уровнем (tileZoom) квадро дерева. Координаты следующих уровней вычисляются деление по полам текущего уровня, кол-во узлов на которое делится текущий уровень равно четырем, всего узлов на уровне равно `2^tileZoom` , где `tileZoom`- порядковый номер уровня (или глубины) в квадродереве. Класс квадолжерева описан в модуле [Node](https://github.com/openglobus/openglobus/blob/master/src/og/quadTree/Node.js), каждый узел инкапсулирует графическое представление участка планеты, которое описано в модуле [Segment](https://github.com/openglobus/openglobus/blob/master/src/og/segment/Segment.js).

```
quadTree/Node:
    neighbors: Node[]
    nodes: Node[]
    segment: Segment
```

```
segment/Segment:

public:
    planet: Planet

    node: Node
    bsphere: Sphere
    bbox: Box

    tileZoom: number
    tilex: number
    tileY: number

    materials: Material[]

    tempVertices: Float64Array
    plainVertices: Float64Array
    terrainVertices: Float64Array
    normalMapNormals: Float64Array

    normalMapTexture: GLTexture
    indexBuffer: GLBuffer

    readyToEngage: bool
    plainProcessing: bool

private:
    _slices: Slice[]
    _extent: Extent
    _extentLonLat: Extent    
```


...

### Controls

...

### Cameras
...

### Lighting and the Sun
...


* ~~3D~~, 
* ~~ECEF~~, 
* ~~WebMercator~~, 
* QuadTree, 
* shaders, 
* ~~RenderNode~~,
* ~~renderer~~,
* ~~handler~~, 
* events,
* controls, 
* layers, 
* entity collections, 
* entity, 
* billboards, 
* labels, 
* rays, 
* geoobjects, 
* strip, 
* polyline, 
* geometrycontrols