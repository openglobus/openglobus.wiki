OpenGlobus allows to display and work with DSM and DEM terrain, a tile format that was proposed and used in Mapbox https://docs.mapbox.com/data/tilesets/reference/mapbox-terrain-rgb-v1/ and MapLibre.

This manual describes the process of working with 3D terrain in openglobus using the [og-tiler](https://github.com/openglobus/og-tiler) tools based on gdal, rasterio and opendronemap. They automate the processing of GeoTIFF elevation files and LAS/LAZ point cloud files and their visualization on a 3D map. These tools are free and provide high accuracy in 3D terrain processing and visualization.

_Elevation Source: SwissALTI3D@swisstopo 0.3 meter DEM, Satellite Imagery source: Microsoft Bing Maps_
<img src="https://github.com/openglobus/openglobus/assets/5452251/16ab88e5-b8c4-4414-a75f-ccd02f2ec35f" width="800px"/>

_Elevation Source: USGS National Map 3DEP 1 meter DEM - ZionNP 2016, Imagery Layer Source: OpenStreetMap_
<img src="https://github.com/openglobus/openglobus/assets/5452251/58b85e80-7f06-473e-ae34-985ce60660a8" width="800px"/>

To display the terrain, first, it is necessary to create a folder with elevation tiles. The basic source for creating elevation tiles is a GeoTiff file with height data. Point clouds in las/laz format are converted to GeoTiff by the opendronemap/odm tool first, and then the elevation tiles are created from the resulting GeoTiff files. og-tiler does both steps by one command.

<img src="https://github.com/openglobus/openglobus/assets/5452251/1cec580c-c8e0-4413-bf79-4fe43c230389" width="480px"/>

The [openglobus/og-tiler](https://github.com/openglobus/og-tiler) tools generate elevation tiles from GeoTiff files: a single file or several files, a folder of GeoTiff files, a zip archive of them, as well as from las/laz point clouds: a single file, a folder or an archive. The tiles of new files are merged into an existing tile set, so new data can be added to it later. The tiles are WebP (or PNG) for the Web Mercator globe and also for the EPSG:4326 and the cube strategies of the other planets. og-tiler uses the tools: [opendronemap/odm](https://github.com/OpenDroneMap/ODM), [rasterio](https://github.com/rasterio/rasterio), [gdal](https://gdal.org/index.html) and [rgbify](https://github.com/mapbox/rio-rgbify). The full description of the options is in the [og-tiler README](https://github.com/openglobus/og-tiler#readme).

# 1. Preparation step

1. Install docker
2. Clone repository https://github.com/openglobus/og-tiler
3. In the repository folder run `./install.sh`

`install.sh` builds the `og-tiler` docker image, checks it by the tests and pulls the `opendronemap/odm` image of the point clouds. Run it again after an update of the repository.

# 2. Generation elevation tiles from GeoTiff

Below are examples of generating terrain tiles from a folder with a set of GeoTiff files and an archive with GeoTiff files.

For the examples in this section, download the catalog with the GeoTiff terrain files [Download catalog with GeoTiff files](https://drive.google.com/file/d/13EaxGgp4gUT483KC8DEAHd17EsPL9gy7/view?usp=drive_link)

### 2.1. Creating of elevation tiles from the folder with GeoTiff files

The basic tool for creating elevation (or terrain) tiles from GeoTiff files - [tif2tiles.sh](https://github.com/openglobus/og-tiler/blob/main/tif2tiles.sh)

**WARNING: For large amounts of data and high resolution, execution can take quite a long time! Therefore, I recommend running scripts in tmux or its analogs.**

`./tif2tiles.sh --s_file <file> | --s_folder <path> | --s_zip <path> --dest <path> --zoom <min-max> [options]`

**Where:**

`--s_file` | `--s_folder` | `--s_zip` - is the data source: **s_file** is a GeoTiff file (it can be given several times), **s_folder** is the folder with GeoTiff files and **s_zip** is the archive with GeoTiff files.

`--dest` - is the destination folder where the terrain tiles will be output. When it has tiles already, the new tiles are merged into them.

`--zoom` - minimum - maximum zoom level, e.g. `--zoom 1-15`.

[`--s_epsg`] - Optionally you can use this parameter if you have a specific projection. For example, if gdal doesn't understand the original projection and can't create tiles in the EPSG:3857 projection, or does it in the wrong place on the globe, you can specify a specific GeoTiff source projection in this parameter, for example `--s_epsg 21390`

[`--t_srs`] - Optionally reprojects the files before the tiles, e.g. to the heights over the geoid: `--t_srs "+proj=latlong +datum=WGS84 +geoidgrids=/usr/share/gdal/egm08_25.gtx"`

[`--format`] - `webp` (default for a new tile set) or `png`.

[`--tilesize`] - `128`, `256` (default) or `512` px.

[`--processes`], [`--cpus`] - the processes of the tiles and the docker cpus, `0-4` by default, e.g. `--cpus 0-15`.

`./tif2tiles.sh --help` prints all the options.

**Example:**

1) Create folder `mkdir -p ~/terrain/usgs/src` and put GeoTiff files with terrain heights from the catalog into it.
2) Go to the **og-tiler** folder, and run the command: `./tif2tiles.sh --s_folder ~/terrain/usgs/src --dest ~/terrain/usgs/dest --zoom 1-17`

As a result, a folder **~/terrain/usgs/dest** will be created in which the terrain tiles `<z>/<x>/<y>.webp` will be located. You can proceed to section 4 - Connection and visualization of the terrain tiles. If you have a specific projection, use the `--s_epsg` parameter at the end, for example `--s_epsg 21390`.

### 2.2. Creating terrain tiles from a zip archive with GeoTif terrain files

The archive is unpacked into a temporary directory, which is then mounted in the docker, and removed after the tiles are made.

**Example:**

1) Put the usgs.zip archive with GeoTiff files in the `~/terrain/usgs/src` folder
2) Go to the **og-tiler** folder, and run the command: `./tif2tiles.sh --s_zip ~/terrain/usgs/src/usgs.zip --dest ~/terrain/usgs/dest --zoom 1-7`

### 2.3. Adding data to a tile set

Every file is cut into tiles, and the tiles are merged into the destination: a new pixel replaces the old one, the pixels with no data keep the old ones. So new files are added to a tile set by the same command with the same `--dest`. When one file must be over another one, as a more detailed DEM over a global one, run two commands, the detailed one second. Do not run two commands into one destination at the same time.

### 2.4. Other planets

The tiles for the cube strategies of the Moon, Mars and other bodies (`EquiangularCubeQuadTreeStrategy`, `CubeQuadTreeStrategy`) are made by `--strategy equiangular` or `--strategy cube`, in the coordinate system of the file itself:

```bash
./tif2tiles.sh --s_file ./Lunar_LRO_LOLA_Global_LDEM_118m_Mar2014.tif --dest ./moon/dem --zoom 0-7 --strategy equiangular
./tif2tiles.sh --s_file ./Lunar_LRO_LOLAKaguya_DEMmerge_60N60S_512ppd.tif --dest ./moon/dem --zoom 0-8 --strategy equiangular
./tif2tiles.sh --s_file ./Lunar_LRO_LROC-WAC_Mosaic_global_100m_June2013.tif --dest ./moon/sat --zoom 0-7 --strategy equiangular --norgbify
```

The tiles are `<face>/<z>/<x>/<y>.webp`, they are displayed by `CubeRgbTerrain` and an `XYZ` layer with the `{f}` face index in the url. See the [og-tiler README](https://github.com/openglobus/og-tiler#cube-tiles).

# 3. Creating terrain from las/laz point clouds

This section provides examples of how to create terrain tiles from las/laz point cloud files. A point cloud is made a GeoTiff DEM by [OpenDroneMap pc2dem.py](https://github.com/OpenDroneMap/ODM/blob/master/contrib/pc2dem/README.md), then the GeoTiff is cut into tiles as in section 2. The `opendronemap/odm` image is pulled by `install.sh`.

### 3.1. Terrain tiles from point clouds [las2tiles.sh](https://github.com/openglobus/og-tiler/blob/main/las2tiles.sh)

`./las2tiles.sh --s_file <file> | --s_folder <path> | --s_zip <path> --resolution <size> --dest <path> --zoom <min-max> [--type dsm|dtm] [options]`

**Where:**

`--s_file` | `--s_folder` | `--s_zip` - a point cloud file (.las or .laz, several times), a folder or an archive of point cloud files. The folder must be writable, the GeoTiff of every point cloud is made next to it and removed after its tiles.

`--resolution` - pixel size of the DEM in the units of the point cloud, meters as a rule. About the spacing of the points, 0.25 - 1 m for airborne lidar: a finer one has no more detail, only the interpolation between the points.

[`--type`] - `dsm` (default): the surface with the buildings and the trees. `dtm`: the ground, only the points classified as ground (class 2).

`--dest`, `--zoom` and the other options are the same as in `tif2tiles.sh`.

**Example:**

1) Download laz files [Nolan Creek LAZ files](https://drive.google.com/drive/folders/1-A8WSUWwMUAoqjtTN_e2BbKg1k6N-NLg?usp=sharing) and put in the folder `~/terrain/lidar/src`
2) From the **og-tiler** repository folder, run the command: `./las2tiles.sh --s_folder ~/terrain/lidar/src --resolution 0.5 --dest ~/terrain/lidar/dest --zoom 1-17 --s_epsg 8715`. After executing the command, height tiles will appear in the `~/terrain/lidar/dest` folder.

**ATTENTION:** _In this case, you have to enter_ `--s_epsg 8715`_, which is NAD83/California zone 2(ftUS) + NAD88 height (ftUS). The heights are in feet, see `heightFactor` in section 4._

**Result:**

<img src="https://github.com/openglobus/openglobus/assets/5452251/e4afb69a-081c-4987-8bad-eb9d48de28af" width="1024px"/>

### 3.2. GeoTiff file from a las/laz point cloud file [las2tif.sh](https://github.com/openglobus/og-tiler/blob/main/las2tif.sh)

To keep the GeoTiff or to look at it first, it is made alone:

`./las2tif.sh --mount <path> --filename <filename> --resolution <resolution> [--type dsm|dtm]`

**Where:**

`--mount` - the folder of the point cloud

`--filename` - input las/laz filename in the mount folder

`--resolution`, [`--type`] - as in `las2tiles.sh`

**Example:**

_The example data was obtained from: Sonoma Veg Map - https://sonomavegmap.org/_

1) Create folder `mkdir -p ~/terrain/lidar/src`.
2) Download file [SOCO_0025_297.laz](https://drive.google.com/file/d/13Wvy7a72Pgor0NJ53FLz2zhM2SSrORPw/view?usp=sharing) and put it in the folder `~/terrain/lidar/src`
3) In the **og-tiler** folder run the command: `./las2tif.sh --mount ~/terrain/lidar/src --filename SOCO_0025_297.laz --resolution 0.5`

As a result of the script execution, the file `SOCO_0025_297.tif` will appear in the directory `~/terrain/lidar/src`.

The GeoTiffs of all the point clouds of a folder are made by [las2tif_folder.sh](https://github.com/openglobus/og-tiler/blob/main/las2tif_folder.sh): `./las2tif_folder.sh --folder ~/terrain/lidar/src --resolution 0.5`, then the tiles of the folder by `./tif2tiles.sh --s_folder ~/terrain/lidar/src --dest ~/terrain/lidar/dest --zoom 1-17 --s_epsg 8715`.

# 4. Connection and visualization of the terrain tiles

Connecting elevation tiles to OpenGlobus using a terrain provider **RgbTerrain**

Parameters for terrain provider:

`url` - Terrain source path url template. `...{s}.../{z}/{x}/{y}.webp` See [HOWTO: using CanvasTiles layer for rendering heatmaps/Layer abstraction - XYZ](https://github.com/openglobus/openglobus/wiki/HOWTO:-using-CanvasTiles-layer-for-rendering-heatmaps#xyz)

`maxZoom` - The deepest zoom where the terrain is loaded. The tiles are loaded on every zoom where they are, where the server has no tile, the heights are made of the nearest parent tile. A tile makes the heights of two zooms below it, so set `maxZoom` to the last zoom of your tiles + 2. Deeper the terrain is not loaded.

`maxNativeZoom` - The last zoom where the tiles are everywhere, e.g. the zoom of a global DEM under a detailed regional one. `getHeightAsync` reads the heights there.

`loadEveryZoom` - By default (`false`) up to `maxNativeZoom` every other zoom is made of its parent tile: fewer requests, a bit coarser terrain from far. `true` loads the tile of every zoom.

`extent` - The area of the tiles, e.g. `[[-113.2, 37.1], [-112.8, 37.5]]`: the terrain is not requested outside it.

`imageSize` - The tile size, `512` for the tiles of `--tilesize 512`.

`heightFactor` - Elevation height multiplier. It can be used to convert feet to meters.

`gridSizeByZoom` - Array of values, where each value corresponds to the size of a 3d elevation tile on the globe. Each value must be a power of two. Greater value is the better visual quality of the terrain. The default one fits most cases.

`elevationCacheSize` - The number of tiles which heights are kept in memory, 1000 by default.

A full list of terrain provider parameters here: [EmptyTerrain](https://github.com/openglobus/openglobus/blob/master/src/terrain/EmptyTerrain.ts), [GlobusTerrain](https://github.com/openglobus/openglobus/blob/master/src/terrain/GlobusTerrain.ts) and [RgbTerrain](https://github.com/openglobus/openglobus/blob/master/src/terrain/RgbTerrain.ts).

```js
const highResTerrain = new RgbTerrain("MyTerrain", {
    url: "//localhost:8080/myterrain/{z}/{x}/{y}.webp",
    maxNativeZoom: 17,
    maxZoom: 19,
    extent: [[-113.2, 37.1], [-112.8, 37.5]],
    heightFactor: 1 / 3.28
});
```

Use it in Globe constructor,

```js
let globus = new Globe({
    ...
    terrain: highResTerrain,
    ...
});
```

or Planet.setTerrain method:

```js
globus.planet.setTerrain(highResTerrain);
```

For LAS/LAZ example use `heightFactor: 1 / 3.28` feet to meters correction.

### 4.1. Examples

Terrain from the first example (tile source is broken now, check the next example):
https://sandbox.openglobus.org/examples/customHiresTerrain

Swisstopo Terrain from the first picture:
https://sandbox.openglobus.org/examples/elevationProfile

Check your geoid model:
https://sandbox.openglobus.org/examples/geoidModel
