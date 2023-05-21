### 3D projection, Triangulation, and geodetic coordinates ECEF translation

Let's say you are in the XYZ coordinate equal to (0,0,1), and looking at the center of a planet, then the three-dimensional coordinate system for you is determined by X, Y, and Z coordinates where the Z axis is the axis directed towards you, X-axis is to the right and Y-axis is up. This system is also known as the [right-handed coordinate system](https://en.wikipedia.org/wiki/Right-hand_rule#:~:text=Coordinates%20are%20usually%20right%2Dhanded,the%20system%20is%20counter%2Dclockwise).

![image](https://user-images.githubusercontent.com/5452251/188640703-b32f6a97-f1eb-4e79-b399-1354876be3b3.png)


The globe - a map - is a plane on which the surface of the earth is projected, and works with geographic coordinates only. In other words, we see a plane map in 3D space, that looks like a sphere. Geographic coordinates are input data for the globe rendering pipeline.

`TODO: globe rendering RENDERING PIPELINE`

To transform geographic coordinates in three-dimensional, the transformation formula is used [geodetic to ECEF coordinates](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion), and in the code: [ellipsoid.lonLatToCartesian](https://github.com/openglobus/openglobus/blob/f1753607dbae3eac0d41e2fa8f971c0fd69f0126/src/og/ellipsoid/Ellipsoid.js#L315).

The globe works with flat rectangular maps. A map is defined by its projection, for instance, [Mercator Projection](https://en.wikipedia.org/wiki/Mercator_projection) - EPSG:3857 is the default map projection for globe maps, because it is widely used in many mapping services _(also the globe supports maps in EPSG:4326 projection)_. A flat rectangular map can be easily represented as a [quad-tree](https://en.wikipedia.org/wiki/Quadtree), that's why you can see the squares when the map is loading. Each of these squares is a [node of the quad-tree of the globe](https://github.com/openglobus/openglobus/blob/master/src/og/quadTree/Node.js).

A quadtree is also convenient to use when filtering invisible nodes; displays only visible nodes.
Because we know the 3D coordinates of the node boundaries, which are represented by a bounding [sphere](https://github.com/openglobus/openglobus/blob/master/src/og/bv/Sphere.js) describing around the node, so we can determine whether the sphere (or node) falls into the scope of the observer's camera, the code is in the [Frustum](https://github.com/openglobus/openglobus/blob/a3f687a2077bec60b232307d3aa66fe768fdc05a/src/og/camera/Frustum.js#L266) module. [Frustum culling](https://en.wikipedia.org/wiki/Hidden_surface_determination#Viewing-frustum_culling) is the process of removing from the [rendering](https://en.wikipedia.org/wiki/Rendering_(computer_graphics)) process those objects that lie completely outside the viewing frustum. Rendering these objects would be a waste of resources since they are not directly visible.

### WebGL Handler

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

### Renderer is an engine of openglobus

**Renderer** is an engine, which uses the Handler and makes function calls to draw a picture on the screen. Also, the renderer handle pointer, keyboard, etc. events and dispatch internal engine state change events, which you can easily subscribe to with the renderer events interface. Inside the renderer initialized buffers for post-processing, surveillance cameras, scenes, and collections of entities are initialized (see below). The renderer includes a list of controls (plugins) and RenderNode scenes.

```
renderer/Renderer

public:
    div: HTMLElement
    handler: Handler

    exposure: number 3.01
    gamma: number 0.47
    backgroundColor: Vec3 = (115 / 255, 203 / 255, 249 / 255)

    activeCamera: Camera

    controls: Control[]

    fontAtlas: FontAtlas

    sceneFramebuffer: Framebuffer
    blitFramebuffer: Framebuffer
    toneMappingFramebuffer: Framebuffer   
    ...

    initialize()
    start()
    ...

    assignPickingColor(obj: any)
    ...

    getCenter()
    getWidth()
    getHeight()

    addControl(control: Control)
    ...

    setCurrentScreen(screenName: string)

    resize()

    addNode(node: RenderNode)
    ...

    getMaxMSAA(internalFormat: string)

    enqueueEntityCollectionsToDraw(entityCollection: EntityCollection)
    

private:
    _renderNodesArr: RenderNode[]

    _msaa: number 4
    _internalFormat: string "RGBA16F"
    _format: string "RGBA"
    _type: string "FLOAT"

    _entityCollections: EntityCollection

    _currentOutput: string "screen", "heights", "picking"
    ...

    _drawEntityCollections()
    _screenFrameMSAA()
    _screenFrameNoMSAA()

    _drawPickingBuffer()
    _drawDepthBuffer()

    _readPickingColor()
    ...
```

### RenderNodes and Planet scene

For more convenient work with the renderer, an object of RenderNode helps. RenderNode - is a scene, an object which could be active, or inactive, it has a virtual method `frame`, which is called on every animation frame when the renderer is running. RenderNode can contain child objects of the RenderNode class. The Planet class is also inherited from the RenderNode class, it describes the scene for rendering and working in a three-dimensional space planet, in this case, the Earth. 

For example, we want to add a scene in which air traffic is displayed, so we create an object inherited from RenderNode class, and then add the object into Planet _(also inherited from RenderNode)_ scene. Another example is a [Ruler](https://github.com/openglobus/openglobus/tree/master/src/og/control/ruler) control, where the scene contains two end markers, one line string, ruler length label, also, the scene handle mouse events, drawing, etc. Thus, working with custom scenes (RenderNode) is much more convenient.

```
scene/RenderNode

public:
    renderer = null
    drawMode: number
    lightEnabled: bool
    entityCollections: EntityCollection[]
    ...
 
    addNode(node: RenderNode)
    ...

    setActive(active: bool)
    isActive(): bool
    
    assign(renderer: Renderer)
    ...

    remove()

    addEntityCollection(entityCollection: EntityCollection, isHidden)
    removeEntityCollection(entityCollection: EntityCollection)

    addLight(light: LightSource)
    ...
        
private:
    _isActive: bool
    _lights: LightSource[]
    ...

```

See more details in the [Planet](https://github.com/openglobus/openglobus/wiki/How-it-works#planet)
```
scene/Planet

public:
    ellipsoid: Ellipsoid
    terrain: EmptyTerrain
    camera: PlanetCamera
    events: Events
    ...

    init()
    setTerrain(terrain: EmptyTerrain)
    ...

    frame()
    memClear()

    getRayIntersectionEllipsoid(ray: Ray)
    getCartesianFromPixelEllipsoid(px: Vec2)
    getLonLatFromPixelEllipsoid(px: Vec2)
    getCartesianFromMouseTerrain()
    getCartesianFromPixelTerrain(px: Vec2)
    getLonLatFromPixelTerrain(px: Vec2)

    getPixelFromCartesian(coords: Vec3)
    getPixelFromLonLat(lonlat: LonLat)

    getDistanceFromPixelEllipsoid(px: Vec2)
    getDistanceFromPixel(px: Vec2)

    stopFlying()

    viewExtent(extent: Extent)
    flyExtent(extent, height, up, ampl, completeCallback, startCallback)
    flyCartesian(cartesian, look, up, ampl, completeCallback, startCallback, frameCallback)
    flyLonLat(lonlat, look, up, ampl, completeCallback, startCallback, frameCallback)
    viewLonLat(lonlat: LonLat, up: Vec3)

    getViewExtent(): Extent

    async getHeightDefault(lonLat: LonLat): Promise<number>
    async getHeightAboveELL(lonLat: LonLat): Promise<number>

protected:
    _layers: Layer[]
    _renderedNodes: Node[]
    _heightFactor: number
    ...

    _quadTree: Node
    _quadTreeNorth: Node
    _quadTreeSouth: Node
    ...

    _ambient: Float32Array
    _diffuse: Float32Array
    _specular: Float32Array
   ...

   _tileLoader: Loader
   _plainSegmentWorker: PlainSegmentWorker
   _terrainWorker: TerrainWorker
   ...

   _preRender()
   _preLoad()
   ...

   _collectRenderNodes()
   _renderScreenNodesPASS()
   _renderHeightPickingFramebufferPASS()
   _renderColorPickingFramebufferPASS()
   _renderDepthFramebufferPASS()
   
   _collectVectorLayerCollections()   
   ...

```


### QuadTree and Segments

In the basic version, the Planet scene includes three quadtrees: two at the poles, and one "big" quadtree describing the web Mercator projection area between them. This quadtree's root node spans the entire web Mercator projection area, with boundaries set from **x=-20037508.34**, **y=-20037508.34** to **x=20037508.34**, **y=20037508.34** in Mercator coordinates, this is also zero zoom level of the quadtree. The coordinates of the next levels (nodes) are calculated by dividing each dimension(width, height) by two of the current level, the number of nodes into which the current level is divided is equal to four, total nodes in the level are equal to `2^tileZoom`, where `tileZoom` - number of the quadtree level, in other words, depth of the node of the tree. The quadtree class is described in the module [Node](https://github.com/openglobus/openglobus/blob/master/src/og/quadTree/Node.js), each node encapsulates a graphical representation of a portion (tile, segment) of the planet, which is described in the module [Segment](https://github.com/openglobus/openglobus/blob/master/src/og/segment/Segment.js). Also, this structure reflects XYZ layer data the same as [Bing Maps Tile System](https://learn.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system), Google Maps, Cesium, OpenLayers, Leaflet etc.

```
quadTree/Node:
    neighbors: Node[]
    nodes: Node[]
    segment: Segment
    ...
    inFrustum: number
    ...

    createChildrenNodes()
    createBounds()
    getState()

    getEqualNeighbor(side: number)
    isBrother(node: Node)
    
    traverseTree(callback: func)
    renderTree(cam: Camera, maxZoom: number, terrainReadySegment: Segment, stopLoading: bool)
    addToRender()
    getCommonSide(side: number)
   
    whileNormalMapCreating()
    whileTerrainLoading()

    destroy()
    clearTree()
    clearBranches()
    destroyBranches()   
    ...   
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

### ShaderProgram

Shaders are one of the most important parts of an engine. In the openglobus, each shader program represents a separate module with its own vertex and fragment program codes and does not include any other external code. Each shader program runs in its own order, and only one program is active at a time. In this case, it's easy to understand and maintain the shaders. The shader is initialized inside the `Program` object, then the program instance is included in `ProgramController`, the controller controls the shader activity, and switches shaders when it's needed. Check the basics here [webglfundamentals](https://webglfundamentals.org/webgl/lessons/webgl-shaders-and-glsl.html) and here [Hello_GLSL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/By_example/Hello_GLSL)

```
webgl/Program

public:
    name: string;
    attributes: Object;
    uniforms: Object;
    
    vertexShader: string;
    fragmentShader: string;

    gl: WebGLContext;

protected:
    _p: WebGLProgram
```
```
webgl/ProgramController

public:
    initialize();
    activate();
    deactivate();
    remove();

    isActive();

    ...

protected:
   _program: Program;
   _handler: Handler;
   _activated: bool;
```


### Controls

Control takes its name from the OpenLayers control class. Control has access to all interfaces of the engine. Control can be added to the renderer or scene object, in this case, control will have the scene object pointer, for instance, `_planet`. In openglobus, there are few initial controls, which improve planet functionality. For instance, `Sun` - a control which rotates sun light source depending on the local time and height above the planet, `MouseNavigation` helps to move the camera around a planet scene with a mouse pointer, etc. Each control has to be inherited from the base `Control`.
```
control/BaseControl

protected:
    _id: number;
    _name: string;
    _active: bool;

public:    
    renderer: Renderer;
    autoActivate: bool;
    
    addTo(object: Renderer | RenderNode);
    remove();
    activate();
    deactivate();
    isActive(): bool;
    isEqual(control: Control): bool;

virtual:
    oninit()
    onadd()
    onremove()
    onactivate()
    ondeactivate()
```

#### Example
TODO: describe an example

### Cameras
В глобусе используется тип PlanetCamera, наследник от класса Camera. PlanetCamera обладает дополнительными свойствами и методами для работы с Planet сценой, напрмиер обладает географичесикми координатами.

camera/Camera

protected:

public:

virtual:


camera/PlanetCamera extends Camera

private:

protected:

public:



### Planet
...

### Lighting and the Sun
...

### Layers
...

### EntityCollection/Entity
...


* ~~3D~~, 
* ~~ECEF~~, 
* ~~WebMercator~~, 
* ~~QuadTree~~, 
* ~~shaders~~, 
* ~~RenderNode~~,
* ~~renderer~~,
* ~~handler~~, 
* events,
* ~~controls~~, 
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