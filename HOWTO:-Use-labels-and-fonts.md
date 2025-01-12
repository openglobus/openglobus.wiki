## Displaying text labels

To display a text label on the map in OpenGlobus, you need to create a vector layer and add an entity `Entity` to it, in the properties of which you specify the parameters `label` and coordinates on the map.

### Example

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});

let towns = new Vector("Towns", {
    entities: [label]	
});

// Or adding it via the method
towns.add(label);

// Or replacing all existing entities with a new one
towns.setEntities([label]);
```

## Font customization

By default, labels are displayed with the `Arial` font unless the face field is specified in the label property. To use a different font, specify its name, for example `Karla-Medium`:

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        face: "Karla-Medium",
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});
```

In order for the font to work, you must specify the path to the font files via the `fontsSrc` parameter in Globe's settings:

```javascript
let globe = new Globe({
    ...
    fontsSrc: "./fonts",
});
```

Example:

(https://sandbox.openglobus.org/examples/moon/moon.html)(https://sandbox.openglobus.org/examples/moon/moon.html).

In this example, the font is located at: `https://sandbox.openglobus.org/examples/moon/fonts/`.

## How the font is organized in OpenGlobus

The font in OpenGlobus consists of two main files:

* `JSON`-file: contains description of font properties (offsets, texture coordinates of characters).
* `PNG`-file: texture atlas of characters.

Font atlas texture example:

![image](https://github.com/user-attachments/assets/1086555d-c9b5-47dd-95b7-b382985d3e29)

For a more in-depth understanding of the technology, you can read [this article](https://levelup.gitconnected.com/msdf-font-rendering-in-webgl-91ce192d2bec).

## Creating fonts for OpenGlobus

Select the font you are interested in in TTF format, for example at [Google Fonts](https://fonts.google.com/), and download it.
The symbol file (Latin alphabet and special characters) is already available in the OpenGlobus repository — [charset.txt](https://github.com/openglobus/openglobus/blob/master/bmfont/charset.txt). If you need a different character set, create your own file.
Generate the font using the program [msdf-bmfont-xml](https://github.com/soimy/msdf-bmfont-xml) using bmfont command line.

## Font generation

The OpenGlobus repository has scripts for Windows (bmfont.cmd) and Linux (bmfont.sh) in the **/bmfont** folder.

Example of a command to generate run the command from the `./bmfont` folder:

```
.\bmfont.cmd .\Karla-Medium.ttf .\temp
```

Once executed, files will appear in the specified `temp` folder:

* **Karla-Medium.png** — Font atlas texure,
* **Karla-Medium.json** — Font glyphs description.

Move them to your fonts folder and specify the path in the `fontsSrc` parameter when initializing `Globe`.

```javascript
let globe = new Globe({
    ...
    fontsSrc: "./fonts",
});
```

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        face: "Karla-Medium",
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});
```

The label on the map will then be displayed with the specified font. You can add other fonts in the same way, as in [Moon example].(https://sandbox.openglobus.org/examples/moon/moon.html).

Using fonts without a map
OpenGlobus fonts can be used without a map. Example:
[https://sandbox.openglobus.org/examples/fonts](https://sandbox.openglobus.org/examples/fonts). Use W,S,A,D and arrow keys to fly around.
