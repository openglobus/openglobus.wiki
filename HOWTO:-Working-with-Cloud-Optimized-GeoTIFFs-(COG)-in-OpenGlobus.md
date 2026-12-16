Written by Mussab Abdalla ([@baloola](https://github.com/baloola)).

# Working with Cloud-Optimized GeoTIFFs in OpenGlobus

A COG (Cloud-Optimized GeoTIFF) is a normal GeoTIFF with its pixels arranged in internal tiles and a pyramid of overviews. Because of that layout, a client can fetch just the bytes it needs with HTTP range requests, and no tile server is involved.

OpenGlobus reads COGs directly in the browser through `GeoTIFFLayer`. You point it at a URL and it streams only the tiles visible on the 3D globe at the current zoom level. Color mapping, band composites, band math and reprojection all happen on the client. You don't need GDAL, a tile server or any pre-processing step.

This article covers the main things you can do with COGs in OpenGlobus:

1. [Basic rendering](#1-basic-rendering)
2. [Loading local files](#2-loading-local-files)
3. [Color scales](#3-color-scales)
4. [RGB and multi-band composites](#4-rgb-and-multi-band-composites)
5. [Multiple sources: band stacking and mosaics](#5-multiple-sources-band-stacking-and-mosaics)
6. [Band math](#6-band-math)
7. [Time series](#7-time-series)
8. [Projections](#8-projections)
9. [Performance parameters](#9-performance-parameters)
10. [Terrain from COGs: GeoTiffTerrain](#10-terrain-from-cogs-geotiffterrain)

Every section links to a live example on the [OpenGlobus examples website](https://sandbox.openglobus.org/examples).

---

## How a COG Gets onto the Globe

When you add a `GeoTIFFLayer` to a planet, OpenGlobus first reads the TIFF header with a range request. For every visible globe tile, it then picks the best-matching overview, requests only the internal tiles that cover it, decompresses them in a Web Worker, applies the color scale, composite or expression, and uploads the result as a texture.

Some details worth knowing:

* **Only the header is read up front.** `whenReady()` resolves once OpenGlobus knows the image size, band count, overviews, CRS, nodata value and band statistics.
* **The overview is chosen per tile.** When you are zoomed out, OpenGlobus reads the coarsest overview. As you zoom in, it switches to finer levels, down to full resolution.
* **Decoded rasters stay in memory.** Raw band values are cached for each tile, so changing a color scale, stretch or expression with `setRenderOptions()` re-colors the visible tiles in place. Nothing is downloaded again.
* **Decompression runs in Web Workers**, so camera movement stays smooth while tiles are decoded. You can tune this with `workerPoolSize`.

---

## 1. Basic Rendering

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiff)

The smallest useful setup needs a globe, a `GeoTIFFLayer` and a URL:

```javascript
import { Globe, OpenStreetMap, GeoTIFFLayer } from "@openglobus/og";

const globe = new Globe({
    target: "globus",
    layers: [new OpenStreetMap()]
});

const layer = new GeoTIFFLayer("Solar Power Potential", {
    src: "https://eox-gtif-public.s3.eu-central-1.amazonaws.com/DHI/v2/SolarPowerPotential_Annual_COG_clipped_3857_fixed.tif",
    opacity: 0.8
});

globe.planet.addLayer(layer);

layer.whenReady().then((meta) => {
    console.log(`${meta.width} x ${meta.height}, ${meta.samplesPerPixel} band(s), EPSG:${meta.crsCode}`);
    globe.planet.flyExtent(layer.getExtent());
});
```

### Layer parameters

`new GeoTIFFLayer(name, options)` accepts the following options. All of them are optional, but you need either `src` or `sources`.

**Source**

| Parameter | Description |
|---|---|
| `src` | The GeoTIFF to read: a URL, `File`, `Blob` or `ArrayBuffer` |
| `sources` | Several GeoTIFFs combined into one layer (see [section 5](#5-multiple-sources-band-stacking-and-mosaics)) |
| `mosaic` | With `sources`: `true` places files side by side instead of stacking their bands |
| `requestOptions` | HTTP options for range requests, e.g. `headers`, `credentials`, `blockSize`, `cacheSize` |

**Rendering**

| Parameter | Description |
|---|---|
| `renderOptions.single` | Single-band rendering: `band`, `colorScale`, `colors`, `domain`, `displayRange`, `clampLow`, `clampHigh`, `expression` |
| `renderOptions.multi` | RGB composite: `r`, `g` and `b`, each `{ band, min, max }` |
| `renderOptions.convertToRGB` | Render a 3+ band file directly as RGB |
| `renderOptions.nodata` | NoData value to make transparent, or `null` to turn masking off |
| `renderOptions.resampleMethod` | `"nearest"` or `"bilinear"` |
| `nodata` | Same as `renderOptions.nodata`, set at the top level |
| `opacity` | Layer opacity from 0 to 1 |

**Projection**

| Parameter | Description |
|---|---|
| `crs` | CRS of the file, e.g. `2193` or `"EPSG:2193"`. Only needed if the file has no GeoKeys |
| `projFunc` | Custom `{ project, unproject }` factory for projections without an EPSG code |

**Performance**

| Parameter | Description |
|---|---|
| `workerPoolSize` | Number of Web Workers that decompress tiles. A shared pool is used if not set |
| `geotiffWorkerPool` | Your own `geotiff.js` worker pool, reused across layers |
| `tileSize` | Size of the textures generated for globe tiles, 256 by default |
| `cacheSize` | Maximum number of decoded tiles kept in memory, 500 by default |
| `useImageCountAsMaximumLevel` | Limit `maxNativeZoom` based on the number of overviews in the file |

**General layer options** (inherited from `Layer`)

| Parameter | Description |
|---|---|
| `visibility` | Whether the layer is shown initially |
| `zIndex` | Drawing order relative to other layers |
| `minZoom` / `maxZoom` | Zoom range in which the layer is shown |
| `minNativeZoom` / `maxNativeZoom` | Zoom range in which tiles are read. Beyond it, existing tiles are stretched |
| `extent` | Restricts the layer to an area |
| `attribution` | Attribution text shown on the map |
| `isBaseLayer` | Treat the layer as a base map |

### Reading the metadata

The promise returned by `whenReady()` resolves with the parsed metadata. You can use it to build UI such as band pickers or slider ranges:

| Field | Description |
|---|---|
| `width`, `height` | Full-resolution size in pixels |
| `samplesPerPixel` | Number of bands |
| `overviewCount` | Number of overview levels |
| `isTiled` | Whether the file uses internal tiling (true for real COGs) |
| `crsCode` | EPSG code read from the GeoKeys |
| `crsResolved` | `false` if the CRS couldn't be resolved and the raster was placed as lon/lat |
| `noData` | NoData value from the GDAL metadata tag |
| `bands` | Per-band `{ min, max }` statistics |

### NoData

OpenGlobus reads the NoData value from the file's GDAL tag and renders those pixels as transparent. If the file has no tag, or the tag is wrong, you can override it:

```javascript
new GeoTIFFLayer("Layer", {
    src: url,
    renderOptions: {
        nodata: 0,                  // a number, "nan", or null to turn masking off
        resampleMethod: "bilinear"  // or "nearest" (better for categorical data)
    }
});
```

---

## 2. Loading Local Files

[▶ Live example](https://sandbox.openglobus.org/examples/localGeoTiff)

`src` doesn't have to be a URL. It also accepts a `File`, `Blob` or `ArrayBuffer`, so users can open a GeoTIFF from their own disk without uploading it anywhere. The file is read locally, and it doesn't need to be a COG:

```html
<input type="file" id="file" accept=".tif,.tiff" />
```

```javascript
let current = null;

document.getElementById("file").addEventListener("change", async (e) => {
    const file = e.target.files[0];
    if (!file) return;

    if (current) {
        current.remove();
        current = null;
    }

    const layer = new GeoTIFFLayer(file.name, {
        src: file,
        renderOptions: { resampleMethod: "bilinear" }
    });

    try {
        const meta = await layer.whenReady();
        globe.planet.addLayer(layer);
        globe.planet.flyExtent(layer.getExtent());
        current = layer;
        console.log(`EPSG:${meta.crsCode}, ${meta.width} x ${meta.height}, ${meta.samplesPerPixel} band(s)`);
    } catch (err) {
        console.error(`Cannot load ${file.name}:`, err);
        layer.remove();
    }
});
```

This example waits for `whenReady()` before adding the layer, so a file that can't be parsed never reaches the globe. The same approach works for drag-and-drop: pass `event.dataTransfer.files[0]` as `src`.

---

## 3. Color Scales

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiff)

A single-band raster such as elevation, temperature or irradiance has no color of its own. OpenGlobus maps its values to colors through a color scale, which you configure in `renderOptions.single`:

```javascript
const layer = new GeoTIFFLayer("Solar Power Potential", {
    src: url,
    renderOptions: {
        single: {
            band: 1,               // 1-indexed, defaults to 1
            colorScale: "inferno",
            domain: [800, 2200]    // values mapped to the start and end of the scale
        }
    }
});
```

**Built-in color scales:** `viridis` (default), `inferno`, `turbo`, `rainbow`, `jet`, `greys`, `earth`, `coolwarm`, `hot`, `cool`.

If you leave out `domain`, OpenGlobus uses the band's min/max statistics. Setting it yourself is often the quickest way to bring out detail, because a few outlier pixels can otherwise squeeze most of the data into a narrow part of the scale.

### Custom colors

You can define your own scale. Pass a list of colors for evenly spaced stops, or `[position, color]` pairs (positions from 0 to 1 across the domain) for precise control:

```javascript
// Evenly spaced
single: { colors: ["#08306b", "#f7fbff"] }

// Explicit stops
single: {
    domain: [0, 3000],
    colors: [
        [0.0, "#1a9850"],
        [0.3, "#fee08b"],
        [0.7, "#d73027"],
        [1.0, "#ffffff"]
    ]
}
```

### Hiding and clamping values

```javascript
single: {
    colorScale: "turbo",
    domain: [0, 100],
    displayRange: [20, 80], // values outside this range become transparent
    clampLow: true,         // values below the domain take the first color (default)
    clampHigh: true         // values above the domain take the last color
}
```

### Changing the style at runtime


<img width="800" height="685" alt="Screencast 2026-10-23 19_40_04" src="https://github.com/user-attachments/assets/85fbb626-d7bb-48fb-aff3-baed826e4a1d" />



`setRenderOptions()` re-colors the layer from the cached rasters, so it is fast enough to call on every slider `input` event:

```javascript
colorScaleSelect.addEventListener("change", () => {
    layer.setRenderOptions({
        single: { band: 1, colorScale: colorScaleSelect.value }
    });
});

opacitySlider.addEventListener("input", (e) => {
    layer.opacity = parseFloat(e.target.value);
});
```

---

## 4. RGB and Multi-Band Composites

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffStacked)

Multi-band imagery, such as a Sentinel-2 true-color `TCI.tif`, renders as RGB without any configuration. To pick which band goes into each screen channel and how it is stretched, use `renderOptions.multi`:

```javascript
const layer = new GeoTIFFLayer("Sentinel-2 RGB", {
    src: "https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A/TCI.tif",
    renderOptions: {
        multi: {
            r: { band: 1, min: 0, max: 200 },
            g: { band: 2, min: 0, max: 200 },
            b: { band: 3, min: 0, max: 200 }
        }
    }
});
```

`min` and `max` set a linear contrast stretch for each channel. If you leave them out, OpenGlobus fills them from the band statistics. Like the color scale, the stretch can be changed live with `setRenderOptions({ multi: {...} })`. The example above connects it to per-channel sliders.

---

## 5. Multiple Sources: Band Stacking and Mosaics

Real datasets are often split across many files. `GeoTIFFLayer` accepts a `sources` array and combines the files in one of two ways.

### Band stacking: several files, one multi-band layer

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffStacked)

Sentinel-2 and Landsat publish **each spectral band as a separate COG**. By default, `sources` stacks the files into one virtual multi-band raster. Band 1 comes from the first file, band 2 from the second, and so on:

```javascript
const base = "https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A";

const layer = new GeoTIFFLayer("Sentinel-2 False Color", {
    sources: [
        { src: `${base}/B04.tif`, max: 4462 }, // band 1: Red
        { src: `${base}/B03.tif`, max: 2820 }, // band 2: Green
        { src: `${base}/B02.tif`, max: 2170 }, // band 3: Blue
        { src: `${base}/B08.tif`, max: 6214 }  // band 4: NIR
    ],
    renderOptions: {
        // Color-infrared composite: vegetation shows up bright red
        multi: {
            r: { band: 4, min: 0, max: 6214 },
            g: { band: 1, min: 0, max: 4462 },
            b: { band: 2, min: 0, max: 2820 }
        }
    }
});
```

Each source item can set:

* `src`: the COG to read (a URL, `File`, `Blob` or `ArrayBuffer`)
* `bands`: which bands to take from that file (1-indexed, defaults to all)
* `min` / `max`: the value range used for the default contrast stretch
* `nodata`: a NoData value for that file only

Only the files that a composite or expression actually uses are downloaded. If you switch from false color to true color, the NIR file is no longer requested.

### Mosaic: several files side by side

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffMosaic)

When a dataset is split into **spatial tiles** (map sheets, survey blocks, adjacent scenes), set `mosaic: true` to merge them into one seamless layer:

```javascript
const layer = new GeoTIFFLayer("NZ Elevation Mosaic", {
    mosaic: true,
    sources: [
        { src: "https://tile-service-raster.s3.us-east-1.amazonaws.com/cogs/as-raster-tile/HM_COG.tif" },
        { src: "https://tile-service-raster.s3.us-east-1.amazonaws.com/cogs/as-raster-tile/HN_COG.tif" }
    ],
    renderOptions: {
        single: { band: 1, colorScale: "earth" }
    }
});
```

In mosaic mode, all sources share the same band layout, and the layer extent is the union of their footprints. For each globe tile, OpenGlobus only queries the sources that overlap it. Band statistics are merged across files, so one color scale stays consistent over the whole mosaic.

---

## 6. Band Math

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffNdvi)

Spectral indices like NDVI, NDWI or NBR are simple formulas over bands. With `renderOptions.single.expression`, OpenGlobus evaluates the formula for every pixel on the client and passes the result through a color scale:

```javascript
const layer = new GeoTIFFLayer("NDVI", {
    src: "https://storage.googleapis.com/pdd-stac/disasters/hurricane-harvey/0831/20170831_172754_101c_3B_AnalyticMS.tif",
    renderOptions: {
        single: {
            expression: "(b4 - b3) / (b4 + b3)", // PlanetScope: b4 = NIR, b3 = Red
            colorScale: "earth",
            domain: [-0.2, 0.8]
        }
    }
});
```

How expressions work:

* Bands are referenced as `b1`, `b2`, … (1-indexed). Only the bands that the expression mentions are fetched.
* An expression is a regular JavaScript expression, so arithmetic, comparisons, ternaries and `Math.*` all work, for example `Math.sqrt(b1 * b1 + b2 * b2)` or `b1 > 3000 ? 1 : 0`.
* If any input band is NoData at a pixel, the result is NoData and the pixel is transparent. Non-finite results such as division by zero become `0`.
* The normalized-difference pattern `(bX - bY) / (bX + bY)` runs on a dedicated fast path.
* Expressions are compiled with `new Function`, so only pass expressions from trusted input. Don't evaluate arbitrary strings from URL parameters.

### Band math across multiple files

Expressions work on stacked sources too, where `bN` refers to the Nth band of the stack. With the Sentinel-2 stack from section 5 (B04 = band 1, B08 = band 4), NDVI is:

```javascript
layer.setRenderOptions({
    single: {
        expression: "(b4 - b1) / (b4 + b1)",
        colorScale: "earth",
        domain: [-0.2, 0.8]
    }
});
```

If the new expression or composite needs bands that aren't loaded yet, OpenGlobus detects it and reloads the affected tiles. Otherwise it only re-colors the cached rasters.

A few common indices:

| Index | Sentinel-2 bands | Expression (stack order B02, B03, B04, B08, B11, B12) |
|---|---|---|
| NDVI (vegetation) | (B08 − B04) / (B08 + B04) | `(b4 - b3) / (b4 + b3)` |
| NDWI (water) | (B03 − B08) / (B03 + B08) | `(b2 - b4) / (b2 + b4)` |
| NBR (burn scars) | (B08 − B12) / (B08 + B12) | `(b4 - b6) / (b4 + b6)` |
| NDMI (moisture) | (B08 − B11) / (B08 + B11) | `(b4 - b5) / (b4 + b5)` |

---

## 7. Time Series

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffTimeseries)

A common way to store a time series is a single GeoTIFF with one band per time step. The example uses a file with 127 bands, one per minute of the same area. To animate it, create one `GeoTIFFLayer` per band and let the `LayerAnimation` control switch between them:

```javascript
import { Globe, Bing, GeoTIFFLayer, control } from "@openglobus/og";

const globe = new Globe({ target: "globus", layers: [new Bing()] });

// Fetch the file once. Every frame layer reads from the same buffer.
const buffer = await fetch("./timeseries.tif").then((r) => r.arrayBuffer());
const BANDS = 127;

const frames = [];
for (let band = 1; band <= BANDS; band++) {
    frames.push(
        new GeoTIFFLayer(`minute ${band - 1}`, {
            src: buffer,
            renderOptions: {
                resampleMethod: "bilinear",
                single: {
                    band,
                    colors: ["#313695", "#74add1", "#e0f3f8", "#fee090", "#f46d43", "#a50026"],
                    domain: [32, 223] // fixed, so colors mean the same thing in every frame
                }
            }
        })
    );
}

const animation = new control.LayerAnimation({
    layers: frames,
    frameSize: BANDS,
    playInterval: 200, // ms per frame
    repeat: true
});

globe.planet.addControl(animation);

frames[0].whenReady().then(() => {
    globe.planet.flyExtent(frames[0].getExtent());
    animation.play();
});
```

Things to keep in mind:

* **Fix the `domain`.** If you leave it out, each frame stretches to its own band statistics, and the colors stop being comparable between time steps.
* **Fetch the file once.** All frames share one `ArrayBuffer`, so the data is downloaded a single time. For a large remote COG, you can pass the URL as `src` instead, and each frame then fetches only the tiles it shows.
* **Drive the UI from the control.** `LayerAnimation` provides `play()`, `pause()`, `stop()` and `setCurrentIndex(i)`, and fires a `change` event with the current frame index. The example uses these to connect a time slider and play/pause buttons.

Time steps stored as **separate files** work the same way: create one layer per file URL and pass them all to `LayerAnimation`.

---

## 8. Projections

Most COGs are not stored in latitude/longitude. Sentinel-2 and Landsat use **UTM zones**, national agencies publish in **national grids** (New Zealand Transverse Mercator, British National Grid, Lambert-93), and drone surveys often use **local engineering systems**. OpenGlobus reprojects all of these on the fly, in the browser.

### How it works

OpenGlobus reads the CRS from the file's GeoKeys, or from the `crs` option, and resolves it in this order:

1. A custom `projFunc`, if you provide one.
2. Built-in formulas for WGS84, Web Mercator and UTM.
3. The bundled `proj4` registry.
4. An automatic lookup on `epsg.io` for any other EPSG code.

OpenGlobus does not reproject every pixel. For each globe tile, it projects an **adaptive grid** of control points into the raster's native CRS. The grid subdivides until the distortion error falls below a quarter of a pixel, and pixels are then interpolated across the grid. This keeps rotated UTM footprints and curved national grids seamless across tile edges, and it stays cheap: zoomed-in tiles use a small 4 × 4 grid.

### Built-in: UTM, Web Mercator, WGS84

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffStacked)

EPSG:4326, EPSG:3857 and all 120 UTM zones (EPSG:32601–32660 and 32701–32760) are handled by built-in formulas. You don't need to configure anything or make any network requests. Every Sentinel-2 example in this article relies on this.

### Any EPSG code: automatic `epsg.io` lookup

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffMosaic)

For other codes, OpenGlobus fetches the PROJ definition from `https://epsg.io/<code>.proj4`, registers it in its bundled `proj4` and renders the layer. If the TIFF header is missing the GeoKeys, set the CRS yourself:

```javascript
const layer = new GeoTIFFLayer("NZTM COG", {
    src: "https://tile-service-raster.s3.us-east-1.amazonaws.com/cogs/as-raster-tile/HM_COG.tif",
    crs: 2193 // only needed if the file lacks projection GeoKeys
});
```

<table>
  <tr>
    <td><img width="350" height="350" alt="COG projected in EPSG:2193 (2D)" src="https://github.com/user-attachments/assets/24fba7e3-2f46-4225-93cd-68115c704bf0" /></td>
    <td><img width="350" height="350" alt="COG reprojected on-the-fly in the Globe" src="https://github.com/user-attachments/assets/266b5d7d-ad14-4e19-b930-eae1811a34d2" /></td>
  </tr>
  <tr>
    <td align="center">COG projected in EPSG:2193 (2D)</td>
    <td align="center">COG reprojected on-the-fly on the Globe</td>
  </tr>
</table>

> [!TIP]
> **Offline or air-gapped?** Register the definition up front with the bundled `proj4`, and OpenGlobus will skip the network lookup:
> ```javascript
> import { proj4 } from "@openglobus/og";
>
> proj4.defs(
>     "EPSG:2193",
>     "+proj=tmerc +lat_0=0 +lon_0=173 +k=0.9996 +x_0=1600000 +y_0=10000000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs +type=crs"
> );
> ```

### Custom projections with `projFunc`

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffCustomProjection)

For systems that have no EPSG code, pass a `projFunc` that returns `{ project, unproject }`. `project` converts `[lon, lat]` to native `[x, y]`, and `unproject` converts back. Set `crs` to a placeholder code so the function is used:

```javascript
import { GeoTIFFLayer, proj4 } from "@openglobus/og";

// Albers Equal Area Conic on NAD27
const converter = proj4(
    "EPSG:4326",
    "+proj=aea +lat_1=33.903634 +lat_2=33.62529 +lat_0=33.764462 +lon_0=-117.474543 +x_0=0 +y_0=0 +datum=NAD27 +ellps=clrk66 +units=m +no_defs"
);

const layer = new GeoTIFFLayer("Custom projection COG", {
    src: "https://download.osgeo.org/geotiff/samples/pci_eg/acea.tif",
    crs: 99999, // placeholder code
    projFunc: (code) =>
        code === 99999
            ? { project: (p) => converter.forward(p), unproject: (p) => converter.inverse(p) }
            : undefined, // fall back to built-ins / epsg.io for other codes
    renderOptions: { single: { colorScale: "inferno" } }
});
```

Create the converter **once**, outside the returned functions, because `project` and `unproject` are called for every grid point of every tile. `projFunc` doesn't have to use `proj4`. You can also write the projection formulas in plain JavaScript. The live example includes a dependency-free implementation of Albers Equal Area.

---

## 9. Performance Parameters

The defaults work well for most datasets. When you load very large rasters, many layers at once (for example, a time series), or data from a slow server, these parameters let you trade memory, CPU and network use against each other.

### Decompression: `workerPoolSize` and `geotiffWorkerPool`

Tiles inside a COG are usually compressed (Deflate, LZW, ZSTD, JPEG…). Decompressing them is the most CPU-intensive part of loading, so it runs in Web Workers instead of on the main thread.

* **Default:** all layers share one pool with `min(navigator.hardwareConcurrency, 4)` workers. The pool is created with the first layer and destroyed when the last layer is removed.
* **`workerPoolSize`:** gives this layer its own dedicated pool of the given size. Use it for a heavy layer that shouldn't compete with others, or to use more cores than the default.
* **`geotiffWorkerPool`:** passes in a `geotiff.js` `Pool` that you created. It is useful for sharing one pool between OpenGlobus and other code. The layer never destroys a pool you passed in.

```javascript
import { Pool } from "geotiff";

const pool = new Pool(6);

const a = new GeoTIFFLayer("A", { src: urlA, geotiffWorkerPool: pool });
const b = new GeoTIFFLayer("B", { src: urlB, geotiffWorkerPool: pool });
```

If the browser doesn't support Web Workers, decoding falls back to the main thread.

### Memory: `cacheSize` and `tileSize`

Each layer keeps two in-memory caches: the decoded band values of each tile, used for instant restyling, and the rendered RGBA image of each tile.

* **`cacheSize`** (default `500`): maximum number of tiles in each cache. When it is full, the oldest tile is evicted first. A higher value makes panning back over visited areas instant but uses more memory. A lower value is a good idea when many layers are loaded at once, as in a time series.
* **`tileSize`** (default `256`): the pixel size of the texture generated for each globe tile. `512` gives sharper results on high-resolution screens, at about four times the memory and decoding work per tile.

As a rough guide, one 256 × 256 rendered tile is 256 KB, plus the raw band values (for example, 128 KB per `Uint16` band). With the defaults, a single layer can grow to a few hundred MB, so lower `cacheSize` when you have many layers.

### Network: `requestOptions`

These options are passed to `geotiff.js` for remote sources:

* **`blockSize`** (default 256 KB): size of each byte-range request. Small internal tiles are fetched together within one block, which saves round trips. Larger blocks mean fewer requests but more unused bytes.
* **`cacheSize`** (default: as many blocks as fit in 32 MB): number of downloaded blocks kept in memory, so that nearby tiles and overviews don't need to be fetched again.
* **`maxRanges`**: lets several byte ranges be combined into one multi-range HTTP request, if the server supports it.
* **`allowFullFile`**: allows downloading the whole file when the server ignores range requests.
* **`headers`** / **`credentials`**: authentication for private buckets, e.g. `headers: { Authorization: "Bearer …" }`.

In addition, each layer runs at most `GeoTIFFLayer.MAX_REQUESTS` (default `8`) tile loads at the same time and queues the rest. Requests for tiles that leave the view are cancelled.

### Zoom limits: `maxNativeZoom` and `useImageCountAsMaximumLevel`

* **`maxNativeZoom`:** the deepest zoom level for which tiles are read. Beyond it, OpenGlobus stretches the existing tiles instead of reading new ones. This is useful for coarse data, such as a 1 km climate grid, where zooming in further adds no detail but would still trigger requests.
* **`useImageCountAsMaximumLevel`:** sets `maxNativeZoom` from the number of overviews in the file.
* **`minNativeZoom`:** the coarsest zoom level for which tiles are read.

### Rendering cost

* **`resampleMethod`:** `"nearest"` is cheaper than `"bilinear"` and is also the right choice for categorical data such as land cover classes.
* **Band math:** expressions are evaluated per pixel in JavaScript. The normalized-difference form `(bX - bY) / (bX + bY)` uses a dedicated fast path. Other expressions are compiled once per tile.
* **Restyling:** `setRenderOptions()` re-colors tiles from the raster cache without downloading anything. It only reloads tiles when the set of bands it needs changes.

### Tips

* **Use real COGs.** Files without internal tiling or overviews (`isTiled: false`, `overviewCount: 0`) force OpenGlobus to read much more data. Convert them with `gdal_translate -of COG input.tif output.tif`.
* **Host data close to your users.** Every new tile is a separate range request. A bucket on another continent adds 150–400 ms per round trip.
* **Make sure CORS allows range requests.** The bucket has to allow `GET` with the `Range` header from your origin.
* **Set `domain` or `min`/`max` explicitly** when you know the value range. This gives better contrast than statistics estimated from overviews.
* **Restyle with `setRenderOptions()`, not by recreating the layer.** Recreating the layer fetches everything again.

---

## 10. Terrain from COGs: GeoTiffTerrain

[▶ Live example](https://sandbox.openglobus.org/examples/geoTiffTerrain) · [▶ Mosaic example](https://sandbox.openglobus.org/examples/geoTiffTerrainMosaic)

A COG with elevation data (DEM, DSM or bathymetry) can be used as the globe's terrain as well as a colored layer. `GeoTiffTerrain` reads heights straight from the file with the same range requests, overviews and on-the-fly reprojection as `GeoTIFFLayer`:

```javascript
import { Globe, OpenStreetMap, GeoTiffTerrain } from "@openglobus/og";

const terrain = new GeoTiffTerrain("USGS Zion", {
    src: "https://terrain.openglobus.org/cog/zion.tif"
});

const globe = new Globe({
    target: "globus",
    terrain,
    layers: [new OpenStreetMap()]
});

terrain.flyExtent();
```

To build one terrain from several files, pass `sources`. They are always treated as a mosaic. Where files overlap, the first one wins, so put the most detailed file first:

```javascript
const terrain = new GeoTiffTerrain("USGS Zion mosaic", {
    sources: [
        { src: "https://terrain.openglobus.org/cog/zion-cog.tif" },
        { src: "https://terrain.openglobus.org/cog/zion-east-cog.tif" }
    ]
});
```

The source parameters `src`, `sources`, `crs`, `projFunc`, `nodata`, `requestOptions`, `workerPoolSize` and `geotiffWorkerPool` work the same way as in `GeoTIFFLayer`. The terrain-specific ones are:

| Parameter | Description |
|---|---|
| `band` | Band with the heights, 1 by default |
| `sampleSize` | Pixels read from the file per globe tile side, 256 by default. Must be a power of two and not less than `plainGridSize` |
| `plainGridSize` | Elevation grid size of a globe tile, 128 by default |
| `maxNativeZoom` | Last zoom level at which heights are read from the file. Found from the file resolution by default |
| `geoidSrc` | Geoid model, EGM84 by default. Set it to `null` if the heights are already measured from the ellipsoid |
| `noDataValues` | Extra height values to treat as NoData, `[-10000]` by default |

### Projections: `crs` and `projFunc`

Heights are reprojected in the browser in the same way as layer rasters, so a DEM in UTM or a national grid works without any configuration. If the file has no GeoKeys, or they are wrong, set the CRS yourself. `crs` accepts an EPSG code, a `proj4` string or WKT:

```javascript
new GeoTiffTerrain("DEM", { src: url, crs: 2193 });
new GeoTiffTerrain("DEM", { src: url, crs: "+proj=utm +zone=12 +datum=NAD83 +units=m +no_defs" });
```

If the projection can't be described that way, pass your own `project` / `unproject` pair in `projFunc`, together with a placeholder `crs` code. See [Custom projections with `projFunc`](#custom-projections-with-projfunc) for a complete example. The same options work for `GeoTiffTerrain`.

### Decompression: `workerPoolSize`

`workerPoolSize` sets how many Web Workers decompress the file's tiles. By default, terrains and layers share one pool of up to 4 workers. Set it to give the terrain its own pool, so that heights don't wait in the same queue as your `GeoTIFFLayer` tiles:

```javascript
new GeoTiffTerrain("DEM", { src: url, workerPoolSize: 4 });
```

More workers help when tiles are slow to decompress, but not when the network is the bottleneck, and every worker takes extra memory. To share your own pool, use `geotiffWorkerPool`. See [Decompression](#decompression-workerpoolsize-and-geotiffworkerpool) in section 9.

---

## Conclusion

OpenGlobus supports Cloud-Optimized GeoTIFFs through `GeoTIFFLayer` and the `GeoTiffTerrain` provider. Both work with different projections and let you define your own.

You can find more GeoTIFF examples on the [OpenGlobus Sandbox](https://sandbox.openglobus.org/examples). They show how to load a GeoTIFF from a local disk, use projections and terrain, animate a GeoTIFF time series, and work with bands:

* [GeoTIFF / COG](https://sandbox.openglobus.org/examples/geoTiff): the simplest way to show a COG
* [Local file](https://sandbox.openglobus.org/examples/localGeoTiff): open a GeoTIFF from your disk
* [Drag and drop](https://sandbox.openglobus.org/examples/dragAndDropEarth): drop files onto the globe
* [Bands](https://sandbox.openglobus.org/examples/geoTiffBands): RGB composite from the bands of one file
* [Stacked bands](https://sandbox.openglobus.org/examples/geoTiffStacked): false color from separate band files
* [NDVI](https://sandbox.openglobus.org/examples/geoTiffNdvi): band math on the fly
* [Time series](https://sandbox.openglobus.org/examples/geoTiffTimeseries): animation over the bands of a file
* [Mosaic](https://sandbox.openglobus.org/examples/geoTiffMosaic): several files as one layer
* [Custom projection](https://sandbox.openglobus.org/examples/geoTiffCustomProjection): your own projection without `proj4`
* [Terrain](https://sandbox.openglobus.org/examples/geoTiffTerrain): heights from a COG
* [Terrain mosaic](https://sandbox.openglobus.org/examples/geoTiffTerrainMosaic): one terrain from several files
