TODO

https://github.com/openglobus/gdal-rio

LIDAR point cloud LAZ to GeoTIF

[docker opendronemap/odm
](https://hub.docker.com/r/opendronemap/odm)

docker run -ti --rm -v /home/mike:/input --entrypoint /code/contrib/pc2dem/pc2dem.py opendronemap/odm /input/<file.las>  --resolution 1.0

Creating elevation tiles

docker run -it --rm -v /media:/media gdal-rio /bin/bash ./exec.sh 1 16 /media/source/Canary20m /media/heights/public/canary20m

Gets geoTiff files from /media/source/Canary20m and creates rgba tiles inside /media/heights/public/canary20m