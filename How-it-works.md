## Introduction

Just imagine, you know nothing, and the only thing you have is a dream. The dream is to make something fun, beautiful, and real, where would you like to travel all your life. Then, you realized that you have only math, a pen and paper, and a nice PC or laptop. The pages above help you to raise the sails of your intentions and move you towards your dreams. Check it out!

https://webglfundamentals.org/webgl/lessons/webgl-fundamentals.html

https://www.youtube.com/c/SketchpunkLabs/videos

http://learnwebgl.brown37.net/

## Meanwhile

### 3D projection, Triangulation, and geodetic coordinates ECEF translation

Let's say you are in the XYZ coordinate equal to (0,0,1), and looking at the center of a planet, then the three-dimensional coordinate system for you is determined by X, Y, and Z coordinates where the Z axis is the axis directed towards you, X-axis is to the right and Y-axis is up. This system is also known as the [right-handed coordinate system](https://en.wikipedia.org/wiki/Right-hand_rule#:~:text=Coordinates%20are%20usually%20right%2Dhanded,the%20system%20is%20counter%2Dclockwise).

Actually, the globe - a map, is a plane on which the surface of the earth is projected, and works with geographic coordinates only. In other words, we see a plane map in 3D space, that looks like a sphere. Geographic coordinates are input data for the globe rendering pipeline.
To transform geographic coordinates in three-dimensional, the transformation formula is used [geodetic to ECEF coordinates](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion), and in the code: [ellipsoid.lonLatToCartesian](https://github.com/openglobus/openglobus/blob/f1753607dbae3eac0d41e2fa8f971c0fd69f0126/src/og/ellipsoid/Ellipsoid.js#L315).

Глобус работает с плоскими прямоуголными картами, например картами заданными в [проекции меркатора](https://en.wikipedia.org/wiki/Mercator_projection), которая является базовой проекцией для глобуса, т.к. она широко используется во многих картографических сервисах (так-же глобус поддерживает карты в проециях WGS84). Плоская прямоугольная структура карт, легко можно представить в виде [квадро-дерева](https://en.wikipedia.org/wiki/Quadtree), именно поэтому вы можете наблюдать квадратики, в момент загрузки. Каждый из таких квадратиков - представляет из себя узел [квадро-дерева глобуса](https://github.com/openglobus/openglobus/blob/master/src/og/quadTree/Node.js).

Квадродерево удобно использовать еще и потому, что в таком случае можно отображать только те узлы которые видны. Т.к. нам известны 3х мерные координаты границ узла, которые представлены описывающей вокруз узла сферой, полученные в результате построения дерева, мы можeм отпределить попадает ли сфера(или узел) в область видимости камеры наблюдателя, код проверки находится в модуле [Frustum](https://github.com/openglobus/openglobus/blob/a3f687a2077bec60b232307d3aa66fe768fdc05a/src/og/camera/Frustum.js#L266). [Frustum](https://github.com/openglobus/openglobus/blob/master/src/og/camera/Frustum.js) - это пирамида области видимости камеры обзора, которая используеется определения попадания 3х мерного объекта в область видимости [камеры](https://github.com/openglobus/openglobus/blob/master/src/og/camera/Camera.js).

...

### Cameras
...

### Lighting and the Sun
...

### Openglobus QuadTree
...

* 3D, 
* ECEF, 
* WebMercator, 
* QuadTree, 
* shaders, 
* renderer,
* handler, 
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