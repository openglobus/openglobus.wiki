# OpenGlobus

**Open-source 3D geospatial engine for high-precision planetary and industrial visualization.**

[![npm](https://img.shields.io/npm/v/@openglobus/og?label=npm)](https://www.npmjs.com/package/@openglobus/og)
[![GitHub stars](https://img.shields.io/github/stars/openglobus/openglobus?style=flat)](https://github.com/openglobus/openglobus/stargazers)
[![License](https://img.shields.io/github/license/openglobus/openglobus)](https://github.com/openglobus/openglobus/blob/master/LICENSE.md)

[Website](https://www.openglobus.org/) ·
[Live examples](https://sandbox.openglobus.org/) ·
[API documentation](https://openglobus.github.io/docs/) ·
[GitHub repository](https://github.com/openglobus/openglobus) ·
[Discussions](https://github.com/openglobus/openglobus/discussions)

---

## What is OpenGlobus?

OpenGlobus is a TypeScript/JavaScript library for building interactive 3D globes, maps, terrain viewers, simulation environments and geospatial applications that run directly in the browser.

The engine is designed to visualize data continuously across very different scales — from an entire planet down to detailed terrain, infrastructure and individual 3D objects. It combines high-resolution terrain, imagery, vector data and dynamic objects in one extensible WebGL-based rendering system.

OpenGlobus has been developed as an independent open-source project since 2013 and is distributed under the [Apache License 2.0](https://github.com/openglobus/openglobus/blob/master/LICENSE.md).

## Key capabilities

- **Multi-resolution terrain rendering** — high-resolution DEM/DSM datasets, custom terrain providers, dynamic terrain updates, elevation profiles and terrain analysis.
- **Geospatial data visualization** — imagery layers, vector layers, labels, billboards, polygons, polylines, points of interest, KML, WMS and XYZ sources.
- **High-precision planetary rendering** — Earth, Moon, Mars, custom ellipsoids and planetary reference models.
- **Real-time 3D objects** — efficient rendering of large collections of primitives and glTF models, including dynamic and terrain-relative objects.
- **Industrial and simulation visualization** — support for articulated mechanisms, robotics, cranes, remote vehicles, telemetry and spatial control interfaces.
- **Built-in interaction tools** — navigation, object selection, drawing, measurement, elevation profiling, layer controls and extensible UI controls.
- **Browser-native deployment** — runs in modern desktop and mobile browsers without a native installation.
- **Extensible architecture** — custom layers, terrain providers, controls, render nodes, shaders and application-specific rendering workflows.

## Quick start

### Create a new project

The fastest way to start is with the OpenGlobus project generator:

```bash
npx create-openglobus
```

It provides starter templates for JavaScript, TypeScript and React.

### Install the core library

```bash
npm install @openglobus/og
```

### React integration

```bash
npm install @openglobus/openglobus-react
```

See the [OpenGlobus React repository](https://github.com/openglobus/openglobus-react) for components and usage details.

## Explore the project

| I want to… | Start here |
| --- | --- |
| See what OpenGlobus can render | [Interactive examples](https://sandbox.openglobus.org/) |
| Look up a class, method or event | [API documentation](https://openglobus.github.io/docs/) |
| Understand the engine structure | [Architecture](https://github.com/openglobus/openglobus/wiki/1.-ARCHITECTURE) |
| Understand how a frame is rendered | [Rendering Pipeline](https://github.com/openglobus/openglobus/wiki/2.-RENDERING-PIPELINE) |
| Learn how planet tiles are selected and rendered | [Planet Rendering](https://github.com/openglobus/openglobus/wiki/4.-PLANET-RENDERING) |
| Work with high-resolution DEM/DSM data | [Terrain from GeoTIFF and LAS/LAZ](https://github.com/openglobus/openglobus/wiki/HOWTO%3A-Display-high%E2%80%90resolution-DSM%2C-DEM-terrain-from-GeoTiff-and-LAS-point-cloud-file-sources) |
| Add text to a scene | [Labels and Fonts](https://github.com/openglobus/openglobus/wiki/HOWTO%3A-Use-labels-and-fonts) |
| Render data-driven raster layers | [Heatmaps with CanvasTiles](https://github.com/openglobus/openglobus/wiki/HOWTO%3A-using-CanvasTiles-layer-for-rendering-heatmaps) |
| Ask a question or propose an idea | [GitHub Discussions](https://github.com/openglobus/openglobus/discussions) |
| Report a bug or request a feature | [GitHub Issues](https://github.com/openglobus/openglobus/issues) |

## Typical use cases

- Planetary and scientific visualization
- High-resolution terrain and landscape analysis
- Digital twins and industrial infrastructure
- Remote and autonomous vehicle monitoring
- Drone, marine and ground-system visualization
- Robotics and articulated mechanism simulation
- Environmental and geospatial research
- Browser-based simulators and interactive 3D applications

## OpenGlobus ecosystem

| Project | Purpose |
| --- | --- |
| [`openglobus`](https://github.com/openglobus/openglobus) | Core TypeScript/JavaScript 3D geospatial engine |
| [`og-examples`](https://github.com/openglobus/og-examples) | Standalone examples and experiments |
| [`create-openglobus`](https://github.com/openglobus/create-openglobus) | Project generator and starter templates |
| [`openglobus-react`](https://github.com/openglobus/openglobus-react) | React components for OpenGlobus |
| [`gdal-rio`](https://github.com/openglobus/gdal-rio) | Tools for preparing tiled elevation data from GeoTIFF and LAS/LAZ sources |

## Contributing

OpenGlobus welcomes bug reports, ideas, documentation improvements, examples and code contributions.

Before contributing, please review:

- [Contributing Guide](https://github.com/openglobus/openglobus/blob/master/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/openglobus/openglobus/blob/master/CODE_OF_CONDUCT.md)
- [Style Guide](https://github.com/openglobus/openglobus/blob/master/STYLEGUIDE.md)
- [Security Policy](https://github.com/openglobus/openglobus/blob/master/SECURITY.md)
- [Changelog](https://github.com/openglobus/openglobus/blob/master/CHANGELOG.md)

If OpenGlobus is useful to you, consider [starring the repository](https://github.com/openglobus/openglobus), sharing the project or [supporting its development](https://opencollective.com/openglobus).

---

**OpenGlobus — precision at all scales.**
