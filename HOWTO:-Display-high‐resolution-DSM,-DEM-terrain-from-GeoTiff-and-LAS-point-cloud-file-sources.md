OpenGlobus так-же позволяет отображать и работать с DSM и DEM рельефом, формат тайлов, который был предложен и используется в Mapbox https://docs.mapbox.com/data/tilesets/reference/mapbox-terrain-rgb-v1/ и MapLibre.

_Elevation Source: SwissALTI3D@swisstopo 0.3 meter DEM, Satellite Imagery source: Microsoft Bing Maps_
<img src="https://github.com/openglobus/openglobus/assets/5452251/16ab88e5-b8c4-4414-a75f-ccd02f2ec35f" width="800px"/>

_Elevation Source: USGS National Map 3DEP 1 meter DEM - ZionNP 2016, Imagery Layer Source: OpenStreetMap_
<img src="https://github.com/openglobus/openglobus/assets/5452251/58b85e80-7f06-473e-ae34-985ce60660a8" width="800px"/>

Для отображения рельефа, сперва необходимо создать каталог с тайлами высот. Базовым источником для создания тайлов высот является файл в формате GeoTiff с рельефом. Облака точек в формате las/laz сперва конвертируем в GeoTiff при помощи инструмента opendronemap/odm, и затем из полученных GeoTiff файлов создаем тайлы высот для визуализации рельефа.

<img src="https://github.com/openglobus/openglobus/assets/5452251/1cec580c-c8e0-4413-bf79-4fe43c230389" width="480px"/>

Библиотека [openglobus/gdal-rio](https://github.com/openglobus/gdal-rio) позволяет генерировать тайлы высот из множества GeoTiff файлов. Например, gdal-rio позволяет создавать тайлы высот используя источник в виде одного zip архива c GeoTiff файлами, каталога с GeoTiff файлами, а так-же архива с облаками точек в файлах las/laz, одного файла облака точек в формате las/laz и каталога из нескольких las/laz файлов. Библиотека gdal-rio использует инструменты: [opendronemap/odm](https://github.com/OpenDroneMap/ODM), [rasterio](https://github.com/rasterio/rasterio), [gdal](https://gdal.org/index.html) и [rgbify](https://github.com/mapbox/rio-rgbify).

# 1. Подготовительный шаг

1. Установите docker
2. Склонируйте репозиторий https://github.com/openglobus/gdal-rio
3. В папке репозитория выполните установку докер-образа `docker build -t gdal-rio .`

# 2. Генерация тайлов высот из GeoTiff

Далее приведены два примера генерации тайлов высот из папки с набором GeoTiff файлов и архива с GeoTiff файлами.

Для примеров из этого раздела скачайте каталог с GeoTiff файлами рельефа [Скачать каталог с GeoTiff файлами](https://drive.google.com/file/d/13EaxGgp4gUT483KC8DEAHd17EsPL9gy7/view?usp=drive_link)

### 2.1. Cоздания тайлов высот из папки с GeoTiff файлами

Основной инструмент создания тайлов высот (или рельефа) из файла GeoTiff - [tif2tiles.sh](https://github.com/openglobus/gdal-rio/blob/main/tif2tiles.sh)

**ВНИМАНИЕ: Для большого колличества данных и высокого разрешения выполнение может занимать довольно продолжительное время! Поэтому рекомендую запускать выполнения скриптов в tmux или его аналогах.**

`./tif2tiles.sh --mount <path> --s_folder | --s_zip <path> --dest <path> --zoom <min-max> [--src_epsg <epsg>]`


**Где:**

`--mount` - это путь к папке, которая будет примонтирована к докеру, в качестве корневого каталога. Относительно нее указывается источник с geotiff фалами в параметре `--s_folder` и `--dest`. С той разницей, что в параметре `--dest` нужно указывать абсолютный путь, т.к. он используеся в докере примонтированной папки.

`--s_zip` | `--s_folder` - это путь к источникам данных, где s_zip означает что источником является архив с фалами geotiff, а s_folder папка с geotif файлами.

`--dest` - это папка назначения, куда будут выводиться полученные тайлы с рельефом.

`--zoom `- минимальный - максимальный уровень зума, напрмиер `--zoom 1-15`.

[`--src_epsg`] - Опционально можно использовать этот параметр, если у вас специфическая проекция. Например если gdal не понимает исходную проекциюи и не может созать тайлы в проекции EPSG:3857, либо делает это не в том месте на глобусе. Можно указать в этом параметре специфическую исходную проекцию geotif, например `--src_epsg 21390`


**Пример:**

1) Создадим папку `mkdir -p ~/terrain/usgs/src` и поместим в нее GeoTiff файлы с рельефом из каталога.
2) Заходим в папку с **gdal-rio**, и выполняем скрипт
`./tif2tiles.sh --mount ~/terrain/usgs --s_folder ./src --dest /dest --zoom 1-17`

В результате будет создана папка **~/terrain/usgs/dest** в которой будут находиться тайлы с рельефом. Можно переходить к пункту 5 - Визуализация полученного рельефа. Если у вас задана специфическая проекция используйте в конце праметр --src_epsg, например `--src_epsg 21390`.


### 2.2. Cоздания тайлов с рельефом из zip архива c GeoTif файлами рельефов

Пути для выполнения скрипта для архива немного отличаются от того что мы делали в случае с папкой. Сперва архив распаковывается во временный каталог, который затем монтируется в докере и запусается основной скрипт. В результате выполнения скрипта будет создана папка **~/terrain/usgs/dest** (если она существует из предыдущего примера, удалите ее). 


**Пример:**

1) Поместим архив usgs.zip с GeoTif файлами в папку `~/terrain/usgs/src`
2) Заходим в папку с **gdal-rio**, и выполняем скрипт
`./tif2tiles.sh --mount ~/terrain/usgs --s_zip ~/terrain/usgs/src/usgs.zip --dest /dest --zoom 1-7`

# 3. Создание GeoTiff файла из las/laz обалака точек

Далее приведены примеры созданая GeoTiff файлов с рельефом из las/laz файла облака точек, и каталога с las/laz файлами облаков точек, из которых можно генерировать тайла высот описанный в п.2.

### 3.1. Пример создание GeoTiff файла с рельефом из las/laz файла облака точек [las2tif.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif.sh)

las2tif.sh исользует [OpenDroneMap pc2dem.py](https://github.com/OpenDroneMap/ODM/blob/master/contrib/pc2dem/README.md)

Для работы скрипта необходимо установить **opendronemap/odm**. Для этого выполните комманду `docker pull opendronemap/odm`.


`./las2tif.sh --mount <path> --filename <filename> --resolution <resolution>`


**Где:**

`--mount` - docker mount folder

`--filename` - input las/laz filename path relative to the mount folder

`--resolution` - resolution in m/px. Default: 0.05


**Пример:**

_Данные были получены из открытого источника Sonoma Veg Map - https://sonomavegmap.org/_

1) Создадим папку `mkdir -p ~/terrain/lidar/src`.
2) Cкачайте файл [SOCO_0025_297.laz](https://drive.google.com/file/d/13Wvy7a72Pgor0NJ53FLz2zhM2SSrORPw/view?usp=sharing) и поместите в папку `~/terrain/lidar/src`
3) Из папки с репозиторием **gdal-rio** Выполните команду: `./las2tif.sh --mount ~/terrain/lidar/src --filename SOCO_0025_297.laz --resolution 0.5`

В результате работы скрипта, в каталоге `~/terrain/lidar/src` появится файл `SOCO_0025_297.laz.tif`.


### 3.2. Cоздание рельефа из las/laz файлов облаков точек [las2tif_folder.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif_folder.sh)

Для работы скрипта необходимо установить opendronemap/odm. Для этого выполните комманду `docker pull opendronemap/odm`.


`./las2tif_folder.sh --folder <path> --resolution <resolution>`


**Где:**

`--folder` - путь к каталогу, где хранятся файлы облаков точек las или laz

`--resolution` - resolution in m/px. Default: 0.05


**Пример:**

1) Скачайте laz файлы [Nolan Creek LAZ files](https://drive.google.com/drive/folders/1-A8WSUWwMUAoqjtTN_e2BbKg1k6N-NLg?usp=sharing) (~2Tb) и поместите в созданную папку `~/terrain/lidar/src`
2) Из папки с репозиторием **gdal-rio** Выполните команду: `./las2tif_folder.sh --folder ~/terrain/lidar/src/ --resolution 0.5`.
3) Псоле завершения выполнения команды, в папке **~/terrain/lidar/src/** появятся geotiff файлы. Можно выполнить команду `./tif2tiles.sh --mount ~/terrain/lidar --s_folder ./src --dest /dest --zoom 1-17`. После выполнения команды в папке `~/terrain/lidar/dest` появятся тайлы с высотами.



# 4. Подключение и визуализация полученных тайлов рельефа

Подключение тайлов высот к OpenGlobus при помощи провайдера рельефа **MapboxTerrain**

Параметры для провайдера рельефа:

`url` - Terrain source path url template. `<...>{s}<...>/{x}/{y}/{z}` See [HOWTO: using CanvasTiles layer for rendering heatmaps/Layer abstraction - XYZ](https://github.com/openglobus/openglobus/wiki/HOWTO:-using-CanvasTiles-layer-for-rendering-heatmaps#xyz)

`maxNativeZoom` - Maximal available terrain zoom level.

`maxZoom` - Maximal visible zoom index when terrain handler works.

`heightFactor` - Elevation height multiplier. It can be used to convert feet to meters.

`gridSizeByZoom` - Array of values, where each value corresponds to the size of a 3d elevation tile on the globe. Each value must be a power of two. Greater value is the better visual quality of the terrain.


Полный список параметров провайдера рельефа с можно посмотреть здесь: [EmptyTerrain](https://github.com/openglobus/openglobus/blob/aa10bfb5c389455446f1ca37fd084183abc7fc17/src/terrain/EmptyTerrain.ts) и [GlobusTerrain](https://github.com/openglobus/openglobus/blob/aa10bfb5c389455446f1ca37fd084183abc7fc17/src/terrain/GlobusTerrain.ts).

```
    var highResTerrain = new MapboxTerrain("MyTerrain", {
        maxZoom: 17,
        url: "//localhost:8080/myterrain/{z}/{x}/{y}.png",
        gridSizeByZoom: [64, 32, 16, 8, 8, 8, 8, 16, 16, 16, 16, 16, 32, 32, 32, 64, 64, 64, 64, 32, 16, 8]
    });
```

### 4.1. Примеры

https://sandbox.openglobus.org/examples/customHiresTerrain

https://sandbox.openglobus.org/examples/elevationProfile