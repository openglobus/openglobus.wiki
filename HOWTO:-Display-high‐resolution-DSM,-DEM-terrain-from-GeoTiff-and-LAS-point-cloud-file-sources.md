OpenGlobus allows to display and work with DSM and DEM terrain, a tile format that was proposed and used in Mapbox https://docs.mapbox.com/data/tilesets/reference/mapbox-terrain-rgb-v1/ and MapLibre.

This manual describes the process of working with 3D terrain in openglobus using gdal-rio library based on gdal, rasterio and opendronemap. This library allows automation of the processing of GeoTIFF elevation files and LAS/LAZ point cloud files and their visualization on a 3D map. These tools are free and provide high accuracy in 3D terrain processing and visualization.

_Elevation Source: SwissALTI3D@swisstopo 0.3 meter DEM, Satellite Imagery source: Microsoft Bing Maps_
<img src="https://github.com/openglobus/openglobus/assets/5452251/16ab88e5-b8c4-4414-a75f-ccd02f2ec35f" width="800px"/>

_Elevation Source: USGS National Map 3DEP 1 meter DEM - ZionNP 2016, Imagery Layer Source: OpenStreetMap_
<img src="https://github.com/openglobus/openglobus/assets/5452251/58b85e80-7f06-473e-ae34-985ce60660a8" width="800px"/>

To display the terrain, first, it is necessary to create a folder with elevation tiles. The basic source for creating elevation tiles is a GeoTiff file with height data. First convert point clouds in las/laz format to GeoTiff using opendronemap/odm tool, and then from the resulting GeoTiff files create elevation tiles for terrain visualization.

<img src="https://github.com/openglobus/openglobus/assets/5452251/1cec580c-c8e0-4413-bf79-4fe43c230389" width="480px"/>

The [openglobus/gdal-rio](https://github.com/openglobus/gdal-rio) library allows you to generate elevation tiles from multiple GeoTiff files. For example, gdal-rio allows you to create terrain tiles using a single zip archive with GeoTiff files, a catalog of GeoTiff files, an archive of point clouds in las/laz files, a single point cloud file in las/laz format, and a catalog of multiple las/laz files as a source. The gdal-rio library uses tools: [opendronemap/odm](https://github.com/OpenDroneMap/ODM), [rasterio](https://github.com/rasterio/rasterio), [gdal](https://gdal.org/index.html) и [rgbify](https://github.com/mapbox/rio-rgbify).

# 1. Preparation step

1. Install docker
2. Clone repository https://github.com/openglobus/gdal-rio
3. In the repository folder, make the installation of the docker image: `docker build -t gdal-rio .`

Optionally: run `./install.sh` from the repository folder.

# 2. Generation elevation tiles from GeoTiff

Below are two examples of generating terrain tiles from a folder with a set of GeoTiff files and an archive with GeoTiff files.

For the examples in this section, download the catalog with the GeoTiff terrain files [Download catalog with GeoTiff files](https://drive.google.com/file/d/13EaxGgp4gUT483KC8DEAHd17EsPL9gy7/view?usp=drive_link)

### 2.1. Creating of elevation tiles from the folder with GeoTiff files

The basic tool for creating elevation (or terrain) tiles from GeoTiff file - [tif2tiles.sh](https://github.com/openglobus/gdal-rio/blob/main/tif2tiles.sh)

**WARNING: For large amounts of data and high resolution, execution can take quite a long time! Therefore, I recommend running scripts in tmux or its analogs.**

`./tif2tiles.sh --mount <path> --s_folder | --s_zip <path> --dest <path> --zoom <min-max> [--s_epsg <epsg>]`


**Where:**

`--mount` - is the path to the folder that will be mounted to docker as the root directory. Regarding it the source with GeoTIFF files is specified in the parameter `--s_folder` и `--dest`. The difference is that you need to specify the absolute path in the `--dest` parameter since it is used in the docker of the mounted folder.

`--s_zip` | `--s_folder` - is the path to the data sources, where **s_zip** means that the source is the archive with GeoTiff files, and **s_folder** is the folder with GeoTiff files.

`--dest` - is the destination folder where the received terrain tiles will be output.

`--zoom `- minimum - maximum zoom level, e.g. `--zoom 1-15`.

[`--s_epsg`] - Optionally you can use this parameter if you have a specific projection. For example, if gdal doesn't understand the original projection and can't create tiles in the EPSG:3857 projection, or does it in the wrong place on the globe, You can specify a specific GeoTiff source projection in this parameter, for example `--s_epsg 21390`


**Example:**

1) Create folder `mkdir -p ~/terrain/usgs/src` and put GeoTiff files with terrain heights from the catalog into it.
2) Go to the **gdal-rio** folder, and run the command: `./tif2tiles.sh --mount ~/terrain/usgs --s_folder ./src --dest /dest --zoom 1-17`

As a result, a folder **~/terrain/usgs/dest** will be created in which the terrain tiles will be located. You can proceed to section 4 - Connection and visualization of the terrain tiles. If you have a specific projection, use the `--s_epsg` parameter at the end, for example `--s_epsg 21390`.


### 2.2. Creating terrain tiles from a zip archive with GeoTif terrain files

The paths for executing the script for the archive are slightly different from what we did in the case of the folder. First, the archive is unpacked into a temporary directory, which is then mounted in the docker and the main script is run. The script will create a folder **~/terrain/usgs/dest** (if it exists from the previous example, delete it).


**Example:**

1) Put the usgs.zip archive with GeoTiff files in the `~/terrain/usgs/src` folder
2) Go to the **gdal-rio** folder, and run the command: `./tif2tiles.sh --mount ~/terrain/usgs --s_zip ~/terrain/usgs/src/usgs.zip --dest /dest --zoom 1-7`

# 3. Creating a GeoTiff file from las/laz point clouds

This section provides examples of how to create GeoTiff terrain files from a las/laz point cloud file, as well as a catalog of las/laz point cloud files from which to generate the terrain tiles described in section 2.

### 3.1. Example of creating GeoTiff file with relief from las/laz point cloud file [las2tif.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif.sh)

las2tif.sh uses [OpenDroneMap pc2dem.py](https://github.com/OpenDroneMap/ODM/blob/master/contrib/pc2dem/README.md)

For the script to work it is necessary to install **opendronemap/odm**. To do this, execute the command `docker pull opendronemap/odm`.


`./las2tif.sh --mount <path> --filename <filename> --resolution <resolution>`


**Where:**

`--mount` - docker mount folder

`--filename` - input las/laz filename path relative to the mount folder

`--resolution` - resolution in m/px. Default: 0.05


**Example:**

_The example data was obtained from: Sonoma Veg Map - https://sonomavegmap.org/_

1) Create folder `mkdir -p ~/terrain/lidar/src`.
2) Download file [SOCO_0025_297.laz](https://drive.google.com/file/d/13Wvy7a72Pgor0NJ53FLz2zhM2SSrORPw/view?usp=sharing) and put it in the folder `~/terrain/lidar/src`
3) In the repo folder **gdal-rio** run the command: `./las2tif.sh --mount ~/terrain/lidar/src --filename SOCO_0025_297.laz --resolution 0.5`

As a result of the script execution, the file `SOCO_0025_297.laz.tif` will appear in the directory `~/terrain/lidar/src`.


### 3.2. Creating relief from las/laz folder of point cloud files [las2tif_folder.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif_folder.sh)

For the script to work it is necessary to install opendronemap/odm. To do this, execute the command `docker pull opendronemap/odm`.


`./las2tif_folder.sh --folder <path> --resolution <resolution>`


**Where:**

`--folder` - path to the directory where the las or laz point cloud files are stored

`--resolution` - resolution in m/px. Default: 0.05


**Example:**

1) Download laz files [Nolan Creek LAZ files](https://drive.google.com/drive/folders/1-A8WSUWwMUAoqjtTN_e2BbKg1k6N-NLg?usp=sharing) (~2Tb) and put in the folder `~/terrain/lidar/src`
2) From the **gdal-rio** repository folder, run the command: `./las2tif_folder.sh --folder ~/terrain/lidar/src/ --resolution 0.5`.
3) After the command has been completed, GeoTIFF files will appear in the **~/terrain/lidar/src/** folder. Run the command `./tif2tiles.sh --mount ~/terrain/lidar --s_folder ./src --dest /dest --zoom 1-17 --s_epsg 8715`. After executing the command, height tiles will appear in the `~/terrain/lidar/dest` folder.

**ATTENTION:** _In this case, you have to enter_ `--s_epsg 8715`_, which is NAD83/California zone 2(ftUS) + NAD88 height (ftUS)_

**Result:**

<img src="https://github.com/openglobus/openglobus/assets/5452251/e4afb69a-081c-4987-8bad-eb9d48de28af" width="1024px"/>



# 4. Connection and visualization of the terrain tiles

Connecting elevation tiles to OpenGlobus using a terrain provider **MapboxTerrain**

Parameters for terrain provider:

`url` - Terrain source path url template. `...{s}.../{x}/{y}/{z}...` See [HOWTO: using CanvasTiles layer for rendering heatmaps/Layer abstraction - XYZ](https://github.com/openglobus/openglobus/wiki/HOWTO:-using-CanvasTiles-layer-for-rendering-heatmaps#xyz)

`maxNativeZoom` - Maximal available terrain zoom level.

`maxZoom` - Maximal visible zoom index when terrain handler works.

`heightFactor` - Elevation height multiplier. It can be used to convert feet to meters.

`gridSizeByZoom` - Array of values, where each value corresponds to the size of a 3d elevation tile on the globe. Each value must be a power of two. Greater value is the better visual quality of the terrain.


A full list of terrain provider parameters here: [EmptyTerrain](https://github.com/openglobus/openglobus/blob/aa10bfb5c389455446f1ca37fd084183abc7fc17/src/terrain/EmptyTerrain.ts) и [GlobusTerrain](https://github.com/openglobus/openglobus/blob/aa10bfb5c389455446f1ca37fd084183abc7fc17/src/terrain/GlobusTerrain.ts).

```
    var highResTerrain = new MapboxTerrain("MyTerrain", {
        maxZoom: 17,
        url: "//localhost:8080/myterrain/{z}/{x}/{y}.png",
        gridSizeByZoom: [64, 32, 16, 8, 8, 8, 8, 16, 16, 16, 16, 16, 32, 32, 32, 64, 64, 64, 64, 32, 16, 8],
        heightFactor: 1 / 3.28
    });
```

Use it in Globe constructor,

```
let globus = new Globe({
    ...
    terrain: highResTerrain,
    ...
});
```

or Planet.setTerrain method:

```
globus.planet.setTerrain(highResTerrain);
```


For LAS/LAZ example use `heightFactor: 1 / 3.28` feet t meters correction.

### 4.1. Examples

Terrain from the first example:
https://sandbox.openglobus.org/examples/customHiresTerrain

Swisstopo Terrain from the first picture:
https://sandbox.openglobus.org/examples/elevationProfile

Check your geoid model:
https://sandbox.openglobus.org/examples/geoidModel