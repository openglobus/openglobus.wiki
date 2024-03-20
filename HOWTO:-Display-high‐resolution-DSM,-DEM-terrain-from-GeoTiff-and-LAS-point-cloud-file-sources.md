Опенглобус так-же поддерживает отображения и работу с DSM и DEM рельефом, формат тайлов, который был предложен и используется в Mapbox https://docs.mapbox.com/data/tilesets/reference/mapbox-terrain-rgb-v1/

![image](https://github.com/openglobus/openglobus/assets/5452251/1cec580c-c8e0-4413-bf79-4fe43c230389)

Для отображения рельефа, сперва необходимо создать каталог с тайлами рельефа. Базовым источником для создания тафлов является файл в формате geotiff с рельефом. 

Для подготовки тайлов с рельефом помогает набор инструментов из библиотеки [openglobus/gdal-rio](https://github.com/openglobus/gdal-rio). gdal-rio позволяет создавать тайлы с рельефом используя источник в виде одного zip файла c файлами geotif, каталога с файлами geotif, архива с облаками точек в файлах las, одного файла облака точек в формате las и каталога с облаками точек - las файлами. gdal-rio использует opendronemap/odm, rasterio, gdal и rgbify исптрументы и библиотеки.

### Подготовительный шаг

1. Склонируйте репозиторий https://github.com/openglobus/gdal-rio
2. В папке репозитория выполните установку докера `docker build -t gdal-rio .`

### 1. Пример создания тайлов с рельефом из папки с GeoTiff фалами

Основной инструмент создания рельефа из файла GeoTiff [tif2tiles.sh](https://github.com/openglobus/gdal-rio/blob/main/tif2tiles.sh)

```
# Options:
#   --mount ...
#   --s_zip | --s_folder ...
#   --dest ...
#   --zoom ...
#   [--src_epsg] ...
#   
# Example: 
#
# 1) ./tif2tiles.sh --mount /mnt/d/terrain/nz --s_zip /mnt/d/terrain/nz/lds-canterbury-amberley-lidar-1m-dem-2012-GTiff.zip --dest /dest --zoom 1-4
#
# 2) ./tif2tiles.sh --mount /mnt/d/terrain/andorra --s_folder ./ --dest /dest --zoom 1-4 --src_epsg 27563
```

### 2. Пример создания тайлов с рельефом из zip архива c GeoTif файлами рельефов

`./tif2tiles.sh --mount /mnt/d/terrain/nz --s_zip /mnt/d/terrain/nz/lds-canterbury-amberley-lidar-1m-dem-2012-GTiff.zip --dest /dest --zoom 1-4`

### 3. Пример создание одного GeoTiff файла с рельефом из одного las файла облака точек [las2tif.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif.sh)

```
#!/bin/bash
# 
# Uses opendronemap/odm docker
# Install: docker pull opendronemap/odm
#
# Options:
#   --mount ...
#   --filename ...
#   --resolution ...
#   
# Example: 
#
# ./las2tif.sh --mount /mnt/d/terrain/usa/chicago --filename LAS_17758875.las --resolution 0.25
```

### 4. Привер создания каталога с файлами рельефа GeoTiff из каталога с las файлами облаков точек [las2tif_folder.sh](https://github.com/openglobus/gdal-rio/blob/main/las2tif_folder.sh)

```
#!/bin/bash
# 
# Uses opendronemap/odm docker
# Install: docker pull opendronemap/odm
#
# Options:
#   --folder ...
#   --resolution ...
#   
# Example: 
#
# ./las2tif_folder.sh --folder /mnt/d/terrain/usa/chicago --resolution 0.25
```

### 5. Визуализация полученного рельефа

Подключение к OpenGlobus при помощи провайлера рельефа MapboxTerrain

```
    var highResTerrain = new MapboxTerrain("MyTerrain", {
        maxZoom: 19,
        url: "//localhost:8080/myterrain/{z}/{x}/{y}.png",
        gridSizeByZoom: [64, 32, 16, 8, 8, 8, 8, 16, 16, 16, 16, 16, 32, 32, 32, 64, 64, 64, 64, 32, 16, 8]
    });
```

Рабчие примеры:

https://sandbox.openglobus.org/examples/customHiresTerrain
https://sandbox.openglobus.org/examples/elevationProfile