# HOWTO: Use labels and fonts

### EXAMPLES
* [https://sandbox.openglobus.org/examples/fonts](https://sandbox.openglobus.org/examples/fonts)
* [https://sandbox.openglobus.org/examples/moon](https://sandbox.openglobus.org/examples/moon)
* [https://sandbox.openglobus.org/examples/mars](https://sandbox.openglobus.org/examples/mars)


***


OpenGlobus renders labels as screen-space text attached to entities. Fonts are rendered from MTSDF texture atlases, which keep text sharp at different sizes and provide high-quality outlines.

A font is loaded automatically when a label using its `face` is added to the scene.

## Displaying a text label

Create an `Entity` with a `label` and add it to a `Vector` layer:

```javascript
import { Entity, Globe, Vector } from "@openglobus/og";

const franceLabel = new Entity({
    lonlat: [2.2192664, 46.7237036, 0],
    label: {
        text: "France",
        face: "Roboto-Regular",
        size: 28,
        color: "rgba(255, 255, 255, 0.95)",
        outline: 2,
        outlineColor: "rgba(0, 0, 0, 0.7)",
        align: "center"
    }
});

const labelsLayer = new Vector("Labels", {
    entities: [franceLabel]
});

const globe = new Globe({
    target: "globus",
    fontsSrc: "/fonts",
    layers: [labelsLayer]
});
```

Entities can also be added after creating the layer:

```javascript
labelsLayer.add(franceLabel);
```

Or all existing entities can be replaced:

```javascript
labelsLayer.setEntities([franceLabel]);
```

## Label options

The most commonly used label options are:

| Option | Description | Default |
|---|---|---|
| `text` | Text displayed by the label | `""` |
| `face` | Font atlas name without the file extension | `"arial"` |
| `size` | Font size in pixels | `24` |
| `color` | Text color | White |
| `opacity` | Label opacity | `1` |
| `outline` | Outline width in pixels; `0` disables it | `0` |
| `outlineColor` | Outline color | Black |
| `align` | Horizontal alignment: `"left"`, `"center"` or `"right"` | `"left"` |
| `letterSpacing` | Additional spacing between characters | `0` |
| `isRTL` | Enables right-to-left text direction | `false` |
| `offset` | Screen-space offset from the entity position | `[0, 0]` |
| `rotation` | Screen-space rotation angle | `0` |

The label inherits several common billboard properties, including `visibility`, `offset`, `rotation`, `alignedAxis` and distance-based scaling.

## Font directory

The `fontsSrc` option specifies the directory from which OpenGlobus loads font atlases:

```javascript
const globe = new Globe({
    target: "globus",
    fontsSrc: "/fonts"
});
```

For a label with:

```javascript
face: "Roboto-Regular"
```

OpenGlobus loads:

```text
/fonts/Roboto-Regular.json
/fonts/Roboto-Regular.png
```

Font loading is lazy: the files are requested only after a label using that font is added to the scene.

The value of `face` must match the filenames exactly, including letter case on case-sensitive servers.

## Fonts included with OpenGlobus

The OpenGlobus repository currently contains the following generated fonts:

- `arial`
- `Roboto-Regular`
- `Karla-Bold`
- `Karla-Italic`
- `Karla-Light`
- `Karla-Medium`
- `Ephesis-Regular`

Their generated atlas files are located in:

```text
res/fonts/
```

The npm package also contains the generated resources under:

```text
node_modules/@openglobus/og/lib/res/fonts/
```

Copy the required font files into a directory served by your application—for example, `public/fonts`—and set:

```javascript
fontsSrc: "/fonts"
```

Only the generated `.json` and `.png` files are required at runtime. The original `.ttf` file is not loaded by the browser.

## Changing a label at runtime

Label properties can be changed without recreating the entity:

```javascript
franceLabel.label.setText("République française");
franceLabel.label.setSize(32);
franceLabel.label.setFace("Karla-Bold");
franceLabel.label.setAlign("center");
franceLabel.label.setLetterSpacing(1.5);
franceLabel.label.setOutline(2);
franceLabel.label.setOutlineColorHTML("rgba(0, 0, 0, 0.8)");
```

Calling `setFace()` loads the requested font automatically if it has not already been loaded.

## Font atlas format

Each OpenGlobus font consists of two files with the same basename:

```text
MyFont-Regular.json
MyFont-Regular.png
```

The files contain:

- `JSON` — glyph metrics, atlas coordinates, font metrics, kerning and distance-field parameters.
- `PNG` — an MTSDF texture atlas containing the generated glyphs.

OpenGlobus supports the JSON format produced by [`msdf-atlas-gen`](https://github.com/Chlumsky/msdf-atlas-gen).

## Creating a custom font

The OpenGlobus repository contains the required tools in the [`fonts`](https://github.com/openglobus/openglobus/tree/master/fonts) directory:

```text
fonts/
├── charset.txt
├── msdf-atlas-gen
├── msdf-atlas-gen.exe
├── ttf2atlas.sh
├── ttf2atlas.cmd
├── ttf2res.sh
└── ttf2res.cmd
```

Place your `.ttf` file in this directory or pass its path to the generation script.

### Linux

From the `fonts` directory:

```bash
./ttf2atlas.sh ./MyFont-Regular.ttf ../res/fonts
```

If necessary, make the tools executable first:

```bash
chmod +x msdf-atlas-gen ttf2atlas.sh
```

To generate the atlas directly into the repository's `res/fonts` directory, you can use the shortcut:

```bash
./ttf2res.sh ./MyFont-Regular.ttf
```

### Windows

From the `fonts` directory:

```bat
ttf2atlas.cmd MyFont-Regular.ttf ..\res\fonts
```

Or use the shortcut:

```bat
ttf2res.cmd MyFont-Regular.ttf
```

After generation, the output directory will contain:

```text
MyFont-Regular.json
MyFont-Regular.png
```

Use the filename without its extension as the label face:

```javascript
label: {
    text: "Custom font",
    face: "MyFont-Regular",
    size: 28
}
```

## Generator settings

The OpenGlobus generation scripts currently use:

```text
Atlas type: MTSDF
Atlas size: 1024 × 1024
Glyph size: 28
Distance range: 12
Padding: 1
Image format: PNG
```

These settings provide consistent glyph metrics and good rendering quality across different label sizes.

## Character sets

Only characters listed in [`fonts/charset.txt`](https://github.com/openglobus/openglobus/blob/master/fonts/charset.txt) are added to the generated atlas.

Before generating a font, make sure that `charset.txt` contains every language, symbol and punctuation character required by your application.

If a character is missing from the atlas, OpenGlobus cannot render it. Update `charset.txt` and regenerate the font.

## Important restrictions

### All loaded atlases must have the same dimensions

OpenGlobus stores fonts in a WebGL texture array. Consequently, every font used by the same renderer must have identical atlas dimensions.

The provided scripts generate `1024 × 1024` atlases. If you change the dimensions, regenerate all fonts that will be used together with the same settings.

Otherwise, OpenGlobus reports:

```text
FontAtlas: all fonts must have identical atlas dimensions for sampler2DArray labels.
```

### Number of fonts

The current renderer supports up to 11 font atlases in one `FontAtlas`.

Each different `face` loaded by the renderer occupies one atlas layer.

### CORS

When fonts are hosted on another domain, the server must allow cross-origin requests for both `.json` and `.png` files.

It is usually simpler to serve the fonts from the same origin as the application.

## Troubleshooting

### The label is not visible

Check the browser console and Network panel. OpenGlobus should request:

```text
{fontsSrc}/{face}.json
{fontsSrc}/{face}.png
```

For example:

```text
/fonts/Roboto-Regular.json
/fonts/Roboto-Regular.png
```

### A font returns 404

Check:

- that `fontsSrc` points to the public font directory;
- that both `.json` and `.png` files exist;
- that both files have the same basename;
- that `face` matches the filename exactly;
- that filename capitalization is correct.

### Some characters are missing

Add the required characters to `fonts/charset.txt` and regenerate the atlas.

### One font works but another does not

Make sure all font atlases have identical image dimensions. The standard OpenGlobus scripts generate `1024 × 1024` atlases.

### OpenGlobus reports that the font is invalid

The console displays a warning similar to:

```text
FontAtlas: font "MyFont-Regular" not found or invalid
```

Verify that the JSON was generated by the current `msdf-atlas-gen` workflow and that its corresponding PNG file is accessible.