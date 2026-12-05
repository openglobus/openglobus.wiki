An OpenGlobus extension is a small package that adds a feature to the globe: a tool, a control, a layer, a terrain provider or even a new behavior. The extension lives in its own repository and on npm, OpenGlobus doesn't need to be changed or rebuilt for it. Applications install the extension from npm or load it at runtime by url, and the [extensions catalog](https://openglobus.github.io/extensions-catalog/) shows it to the other users.

This manual describes the whole way of an extension on the example of the **hello world** extension: from the repository to the catalog page. The extension adds the "Hello, world!" label to the globe and removes it when the extension is removed.

The steps are:

1. Creating the repository: from the template or from npm init
2. Programming the extension
3. Checking the extension in the globe
4. Version, publishing to npm and the catalog pull request
5. The extension is available
6. Additional information: the host, Globe and Renderer, dependent extensions

In the examples below `myname` is your GitHub and npm user name, replace it with yours.

# 1. Creating the repository

**Requirements:** [Node.js](https://nodejs.org/) 22 or newer, a [GitHub](https://github.com) account and an [npm](https://www.npmjs.com/signup) account.

There are two ways: the repository is made from the template in one click ([1.1](#11-from-the-template)), or the same project is made by hand from `npm init` ([1.2](#12-from-scratch-by-npm-init)). The result is the same, choose either.

### 1.1. From the template

[openglobus/extension-template](https://github.com/openglobus/extension-template) is a GitHub template repository, it has the **hello world** extension ready to build and publish.

1. Open https://github.com/openglobus/extension-template. At the top right of the page, next to the **Code** button, there is a big green button **Use this template**. Press it and choose **Create a new repository**.
2. Choose your account as the owner, write the repository name, e.g. `openglobus-ext-hello`, and press **Create repository**.

GitHub creates a new repository in your account with the copy of the template files. It isn't a fork: the history starts from one new commit, and the repository isn't linked to the template.

3. Clone the new repository and install the packages:

```sh
git clone https://github.com/myname/openglobus-ext-hello.git
cd openglobus-ext-hello
npm install
```

Then go to section 1.3.

### 1.2. From scratch, by npm init

The same project is made step by step, so every file of it is clear.

1. Create an empty repository `openglobus-ext-hello` on GitHub (**New repository**, without README and .gitignore), clone it and create the npm package in it:

```sh
git clone https://github.com/myname/openglobus-ext-hello.git
cd openglobus-ext-hello
npm init -y
```

`npm init -y` creates `package.json` with the default values, it is changed in step 3.

2. Install OpenGlobus, TypeScript and Vite for the development and the build:

```sh
npm install --save-dev @openglobus/og@1.0.0-rc.52 typescript@5 vite
```

3. Open `package.json` and make it so:

```json
{
    "name": "@myname/openglobus-ext-hello",
    "version": "1.0.0",
    "description": "Hello world extension for OpenGlobus",
    "type": "module",
    "license": "Apache-2.0",
    "keywords": [
        "openglobus-extension"
    ],
    "exports": {
        ".": {
            "types": "./dist/index.d.ts",
            "import": "./dist/index.js"
        }
    },
    "files": [
        "dist/"
    ],
    "sideEffects": false,
    "scripts": {
        "dev": "vite",
        "build": "vite build && tsc"
    },
    "peerDependencies": {
        "@openglobus/og": "^1.0.0-rc.52"
    },
    "devDependencies": {
        "@openglobus/og": "^1.0.0-rc.52",
        "typescript": "^5.9.3",
        "vite": "^8.4.1"
    }
}
```

Keep `devDependencies` as `npm install` wrote them. The fields `name`, `keywords` and `peerDependencies` are explained in section 1.3, the others:

`type` - `module`, the extension is an ES module. `npm init` writes `commonjs`, change it.

`exports` - the files the application imports: the code `dist/index.js` and the types `dist/index.d.ts`. The catalog takes the CDN url of the extension from here.

`files` - only `dist/` is published to npm.

`scripts` - `npm run dev` starts the dev page, `npm run build` builds `dist/index.js` and the types.

4. Create `tsconfig.json`, TypeScript writes only the types `dist/*.d.ts`, the code is built by Vite:

```json
{
    "include": ["src"],
    "compilerOptions": {
        "target": "es2021",
        "module": "ESNext",
        "moduleResolution": "Bundler",
        "strict": true,
        "skipLibCheck": true,
        "declaration": true,
        "emitDeclarationOnly": true,
        "outDir": "dist"
    }
}
```

5. Create `vite.config.ts`, the build to one file `dist/index.js`:

```ts
import { defineConfig } from "vite";
import pkg from "./package.json" with { type: "json" };

export default defineConfig({
    define: {
        __VERSION__: JSON.stringify(pkg.version),
        __OG_RANGE__: JSON.stringify(pkg.peerDependencies["@openglobus/og"])
    },
    build: {
        lib: {
            entry: "src/index.ts",
            fileName: "index",
            formats: ["es"]
        },
        rollupOptions: {
            external: ["@openglobus/og"],
            output: { codeSplitting: false }
        }
    }
});
```

**Where:**

`define` - puts the version of `package.json` and the supported OpenGlobus versions into the code, see section 2.

`external` - OpenGlobus isn't put into `dist/index.js`, the application gives its own.

`codeSplitting: false` - one file, `globe.extensions.load` can't load chunks.

6. Create `src/extension.ts` with the code of section 2 and `src/index.ts`, the package entry:

```ts
export type { IHelloExports } from "./extension";
export { default } from "./extension";
```

7. Create the dev page: `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>Extension dev page</title>
    <style>
        body { margin: 0; }
        #earth { position: absolute; width: 100%; height: 100%; }
        #panel { position: absolute; top: 10px; left: 10px; z-index: 1; }
    </style>
</head>
<body>
<div id="earth"></div>
<div id="panel">
    <button id="add">Add</button>
    <button id="remove">Remove</button>
</div>
<script type="module" src="./dev.ts"></script>
</body>
</html>
```

and `dev.ts`:

```ts
import "@openglobus/og/styles";
import { Globe, OpenStreetMap } from "@openglobus/og";
import hello from "./src/index";

const globe = new Globe({
    target: "earth",
    layers: [new OpenStreetMap()],
    fontsSrc: "/node_modules/@openglobus/og/lib/res/fonts",
    extensions: [hello]
});

document.getElementById("add")!.onclick = () => globe.extensions.add(hello);
document.getElementById("remove")!.onclick = () => globe.extensions.remove(hello.id);
```

8. Create `.gitignore`:

```
node_modules
dist
```

The project is ready:

```
openglobus-ext-hello/
├── src/
│   ├── extension.ts
│   └── index.ts
├── .gitignore
├── dev.ts
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

The template of section 1.1 has the same files and also `.github/workflows/build.yml`: GitHub Actions builds the extension on every push and pull request.

### 1.3. The project files and package.json

**The project has:**

`src/extension.ts` - the extension itself.

`src/index.ts` - the package entry, exports the extension.

`dev.ts`, `index.html` - the dev page with the globe and the extension, it isn't published.

`vite.config.ts` - the build to one file `dist/index.js`.

`package.json` - the package name, version and the supported OpenGlobus versions.

In `package.json` set `name`, `description` and `license`:

```json
{
    "name": "@myname/openglobus-ext-hello",
    "version": "1.0.0",
    "description": "Hello world extension for OpenGlobus",
    "license": "Apache-2.0",
    "keywords": [
        "openglobus-extension"
    ],
    "peerDependencies": {
        "@openglobus/og": "^1.0.0-rc.52"
    },
    "devDependencies": {
        "@openglobus/og": "^1.0.0-rc.52",
        ...
    }
}
```

**Where:**

`name` - the npm package name, it must be free on npm: `npm view <name>` answers 404. Your scope `@myname/...` is always free for you, the name without a scope, e.g. `openglobus-ext-hello`, can be taken by someone else.

`keywords` - keep `openglobus-extension`, the catalog accepts only the packages with it.

`peerDependencies` - the OpenGlobus versions the extension works with. OpenGlobus isn't put into the extension, the application gives its own. Keep `@openglobus/og` there, the catalog checks it too.

`devDependencies` - the OpenGlobus version you develop and check the extension with.

**ATTENTION:** _Don't move_ `@openglobus/og` _to_ `dependencies`_. Then the application gets the second copy of OpenGlobus, and the classes of the extension are not the classes of the globe._

# 2. Programming the extension

The extension is described by `defineExtension` in `src/extension.ts`:

```ts
import { defineExtension, Entity, Vector } from "@openglobus/og";
import type { ExtensionHost } from "@openglobus/og";

declare const __VERSION__: string;
declare const __OG_RANGE__: string;

export interface IHelloExports {
    layer: Vector;
}

export default defineExtension<IHelloExports>({
    id: "myname.hello",
    version: __VERSION__,
    og: __OG_RANGE__,
    extensionApi: "^1",

    activate(host: ExtensionHost): IHelloExports {
        const layer = new Vector("Hello", {
            entities: [
                new Entity({
                    lonlat: [0, 0, 0],
                    label: { text: "Hello, world!", size: 40, color: "white", outline: 2 }
                })
            ]
        });

        host.globe?.planet.addLayer(layer);

        return { layer };
    },

    deactivate(host: ExtensionHost) {
        host.get<IHelloExports>("myname.hello")?.exports?.layer.remove();
    }
});
```

**Where:**

`id` - the unique extension id `author.name`, e.g. `myname.hello`. The catalog card has the same name. In the template the id is `author.hello` in `id` and in `deactivate`, change both.

`version`, `og` - the extension version and the supported OpenGlobus versions. They are taken from `version` and `peerDependencies` of `package.json` at the build, don't write them by hand.

`extensionApi` - the version of the extensions API, `"^1"`.

`activate(host)` - it is called when the globe is ready. `host.globe` is the globe, `host.renderer` is its renderer. What `activate` returns is the extension exports, the application gets them by `globe.extensions.get(id).exports`. More about `host` is in section 6.1.

`deactivate(host)` - it is called when the extension is removed, it removes everything `activate` added: the layers, the controls, the event handlers.

**Two rules for the code:**

1. Import OpenGlobus only from `"@openglobus/og"`. When the extension is loaded at runtime, this import gets the OpenGlobus of the page.
2. The extension is one file `dist/index.js`, the template builds it so. Don't split it into chunks: `globe.extensions.load` can't import them.

# 3. Checking the extension in the globe

### 3.1. The dev page

```sh
npm run dev
```

Open the url that vite prints, e.g. http://localhost:5173. The page has the globe with the extension, the label is at 0°, 0° in the Gulf of Guinea. The **Remove** and **Add** buttons check that `deactivate` removes everything and `activate` adds it again. The page changes after every save of the code.

### 3.2. The built file

The application gets the built file, so check it too, the same way as the users load it. Build the extension:

```sh
npm run build
```

`dist/index.js` and the TypeScript types `dist/index.d.ts` appear. Create `test.html` in the repository folder:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>Extension test</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@openglobus/og@1.0.0-rc.52/lib/og.css" />
    <style>
        html, body { margin: 0; width: 100%; height: 100%; }
        #earth { width: 100%; height: 100%; }
    </style>
</head>
<body>
<div id="earth"></div>
<script type="module">
    import { Globe, OpenStreetMap } from "https://cdn.jsdelivr.net/npm/@openglobus/og@1.0.0-rc.52/lib/og.es.js";

    const globe = new Globe({
        target: "earth",
        layers: [new OpenStreetMap()],
        fontsSrc: "https://cdn.jsdelivr.net/npm/@openglobus/og@1.0.0-rc.52/lib/res/fonts"
    });

    await globe.extensions.load("./dist/index.js");

    console.log(globe.extensions.list());
</script>
</body>
</html>
```

The page is opened from a web server, the browser doesn't load modules from `file://`:

```sh
npx http-server -c-1
```

Open http://localhost:8080/test.html. The label is on the globe, and the console has the extension with `state: "active"`. `test.html` isn't published, `files` of `package.json` has only `dist/`.

**If something is wrong, the console tells it:**

* `Extension "myname.hello" is built for openglobus ^1.0.0-rc.52, current is ...` - the warning, OpenGlobus of the page is out of `peerDependencies`. The extension is still added, with `globe.extensions.add(ext, { strict: true })` it isn't.

* `Extension "myname.hello" needs extension API ...` - `extensionApi` doesn't fit this OpenGlobus, the extension isn't added.

* `... has no default export with an extension` - `src/index.ts` doesn't export the extension by default.

# 4. Version and publishing

### 4.1. Version

The first version `1.0.0` is in `package.json` already. A new version is set by `npm version`, it changes `package.json` and makes a git commit with a tag:

```sh
npm version patch   # 1.0.0 -> 1.0.1, fixes
npm version minor   # 1.0.0 -> 1.1.0, new features
npm version major   # 1.0.0 -> 2.0.0, the exports or the options of the extension are changed
```

When a new OpenGlobus version is supported, change `peerDependencies` too.

### 4.2. Publishing to npm

```sh
npm login
npm run build
npm publish --access public
```

`--access public` is needed for a scoped package `@myname/...` once, at the first publishing. After it the package is on https://www.npmjs.com/package/@myname/openglobus-ext-hello and on the CDN:

`https://cdn.jsdelivr.net/npm/@myname/openglobus-ext-hello@1.0.0/dist/index.js`

Push the code and the tags to GitHub: `git push --follow-tags`.

**ATTENTION:** _npm needs a few minutes after the publishing. Until then the package can be not found, so wait before the next step._

### 4.3. Sending to the extensions catalog

The [openglobus/extensions-catalog](https://github.com/openglobus/extensions-catalog) repository keeps only the cards with the links, the code stays in your repository and on npm.

1. Fork [openglobus/extensions-catalog](https://github.com/openglobus/extensions-catalog) and clone the fork.
2. Add the card `extensions/myname.hello.json`, the file name is the extension id:

```json
{
    "id": "myname.hello",
    "name": "Hello world",
    "description": "Adds the Hello, world! label to the globe.",
    "npm": "@myname/openglobus-ext-hello",
    "repo": "https://github.com/myname/openglobus-ext-hello"
}
```

**Where:**

`id` - the extension id, the same as in `src/extension.ts` and in the file name.

`name` - the name on the catalog page.

`description` - what the extension does, up to 200 characters.

`npm` - the npm package name.

`repo` - the https url of the repository.

3. Check the card:

```sh
node scripts/build.mjs
```

The script checks the card and the npm package: the `openglobus-extension` keyword, `@openglobus/og` in `peerDependencies`, the license and the module file. When everything is right, it prints `N extensions in dist/catalog.json and dist/index.html`, and `dist/index.html` is the catalog page with your extension, open it to look at the card.

4. Commit the card, push it to the fork and open a pull request to `openglobus/extensions-catalog`. The pull request has the checklist, GitHub Actions runs the same check.

The card is accepted when the check passes and the description is clear. The pull request has only the card, the pull requests with the extension code are closed.

# 5. The extension is available

After the merge the extension is on the [extensions page](https://openglobus.github.io/extensions-catalog/) and in [catalog.json](https://openglobus.github.io/extensions-catalog/catalog.json) with the latest version from npm and its CDN url.

The users connect it in two ways. In an application with a bundler, install it from npm:

```sh
npm install @myname/openglobus-ext-hello
```

```js
import hello from "@myname/openglobus-ext-hello";

const globe = new Globe({
    ...
    extensions: [hello]
});
```

or add it to a globe that is already there:

```js
await globe.extensions.add(hello);
```

Or load it at runtime by url, without the installation:

```js
await globe.extensions.load("https://cdn.jsdelivr.net/npm/@myname/openglobus-ext-hello@1.0.0/dist/index.js");
```

When OpenGlobus is bundled into the application, pass it to `load`, so the extension takes the classes of the application:

```js
import * as og from "@openglobus/og";

await globe.extensions.load("https://cdn.jsdelivr.net/npm/@myname/openglobus-ext-hello@1.0.0/dist/index.js", { og });
```

The extension is removed by its id: `globe.extensions.remove("myname.hello")`.

New versions don't need a new pull request to the catalog. Publish them to npm (section 4.1 - 4.2), the catalog takes the latest version from npm every day.

### 5.1. Examples

The official extensions, from the simplest to the bigger ones, are in [openglobus/og-extensions](https://github.com/openglobus/og-extensions/tree/main/packages):

* [hello](https://github.com/openglobus/og-extensions/tree/main/packages/hello)
* [visible-extent](https://github.com/openglobus/og-extensions/tree/main/packages/visible-extent)
* [ruler](https://github.com/openglobus/og-extensions/tree/main/packages/ruler)
# 6. Additional information

### 6.1. The host parameter

`activate` and `deactivate` get `host`, the extensions host of the renderer: `ExtensionHost`. Every renderer has its own host, so two globes on one page have their own extensions. `globe.extensions` and `globe.renderer.extensions` are the same host.

**The host has:**

`host.renderer` - the renderer, it is always there.

`host.globe` - the globe, or `null` when the extension is added to a renderer without a globe (section 6.2).

`host.get(id)` - the extension info: `state`, `exports` and `error`. `exports` is what `activate` returned. So the extension gets its own exports in `deactivate`, and the exports of the other extensions (section 6.3).

`host.has(id)` - `true` when the extension is active.

`host.list()` - all added extensions.

`host.add`, `host.load`, `host.remove` - the same methods as `globe.extensions.add`, `load` and `remove`.

`host.events` - the events `extension:ready`, `extension:error` and `extension:removed`, the callback gets the extension info.

`activate` is called when the renderer is initialized, so the planet, its layers and the camera are already there. `activate` can be async, then the extension is active when its promise resolves. The second parameter has `signal`, it is aborted when the extension is removed or the globe is destroyed before the activation ends:

```ts
async activate(host: ExtensionHost, { signal }) {
    const response = await fetch("https://example.com/points.json", { signal });
    const points = await response.json();
    ...
}
```

### 6.2. Globe and Renderer

An extension is added to the `Globe` and also to the `Renderer` without a planet, e.g. a scene with 3d models. Such an extension uses only `host.renderer`:

```ts
import { defineExtension, scene } from "@openglobus/og";
import type { ExtensionHost } from "@openglobus/og";

declare const __VERSION__: string;
declare const __OG_RANGE__: string;

export interface IAxesExports {
    axes: scene.Axes;
}

export default defineExtension<IAxesExports>({
    id: "myname.axes",
    version: __VERSION__,
    og: __OG_RANGE__,
    extensionApi: "^1",

    activate(host: ExtensionHost): IAxesExports {
        const axes = new scene.Axes();
        host.renderer.addScene(axes);
        return { axes };
    },

    deactivate(host: ExtensionHost) {
        const axes = host.get<IAxesExports>("myname.axes")?.exports?.axes;
        if (axes) host.renderer.removeNode(axes);
    }
});
```

The renderer is made on a `<canvas id="frame">`, the extensions are given the same way as to the globe:

```js
import { Renderer, SimpleNavigation, Vec3 } from "@openglobus/og";
import axes from "@myname/openglobus-ext-axes";

const renderer = new Renderer("frame", {
    controls: [new SimpleNavigation()],
    extensions: [axes]
});

renderer.activeCamera.set(new Vec3(10, 10, 10), new Vec3(0, 0, 0));
renderer.activeCamera.update();
```

or later: `await renderer.extensions.add(axes)`, `await renderer.extensions.load(url)`.

On a renderer `host.globe` is `null`. The hello extension of section 2 uses `host.globe?.planet`, so on a renderer it adds nothing. An extension that can't work without the globe says it in `activate`:

```ts
activate(host: ExtensionHost) {
    if (!host.globe) {
        throw new Error("myname.hello needs a Globe");
    }
    ...
}
```

The extension is not added then, the console has `Extension "myname.hello" failed: Error: myname.hello needs a Globe`.

### 6.3. Dependent extensions

An extension can use another extension: its exports, its layers and its controls. It is set in `requires`. For example, the **hello blink** extension blinks the label of the hello extension every second. It is made the same way as hello: its own repository (section 1), e.g. `openglobus-ext-hello-blink`, and the hello package for the types:

```sh
npm install --save-dev @myname/openglobus-ext-hello
```

`src/extension.ts`:

```ts
import { defineExtension } from "@openglobus/og";
import type { ExtensionHost } from "@openglobus/og";
import type { IHelloExports } from "@myname/openglobus-ext-hello";

declare const __VERSION__: string;
declare const __OG_RANGE__: string;

export interface IBlinkExports {
    timer: number;
}

export default defineExtension<IBlinkExports>({
    id: "myname.hello-blink",
    version: __VERSION__,
    og: __OG_RANGE__,
    extensionApi: "^1",
    requires: { "myname.hello": "^1.0.0" },

    activate(host: ExtensionHost): IBlinkExports {
        const { layer } = host.get<IHelloExports>("myname.hello")!.exports!;
        const timer = window.setInterval(() => layer.setVisibility(!layer.getVisibility()), 1000);
        return { timer };
    },

    deactivate(host: ExtensionHost) {
        clearInterval(host.get<IBlinkExports>("myname.hello-blink")?.exports?.timer);
        host.get<IHelloExports>("myname.hello")?.exports?.layer.setVisibility(true);
    }
});
```

**Where:**

`requires` - the ids of the required extensions and their versions. The host activates hello first, so in `activate` of blink the exports of hello are there.

`import type` - only the TypeScript types of hello, its code isn't put into `dist/index.js` of blink. The application adds hello itself.

Add hello to `peerDependencies` of `package.json` of blink, then npm installs it together with blink:

```json
"peerDependencies": {
    "@openglobus/og": "^1.0.0-rc.52",
    "@myname/openglobus-ext-hello": "^1.0.0"
}
```

**Connection:**

The application adds both extensions, the order doesn't matter:

```js
import hello from "@myname/openglobus-ext-hello";
import blink from "@myname/openglobus-ext-hello-blink";

const globe = new Globe({
    ...
    extensions: [hello, blink]
});
```

or at runtime, by one `load` call:

```js
await globe.extensions.load([
    "https://cdn.jsdelivr.net/npm/@myname/openglobus-ext-hello-blink@1.0.0/dist/index.js",
    "https://cdn.jsdelivr.net/npm/@myname/openglobus-ext-hello@1.0.0/dist/index.js"
]);
```

They are removed in the reverse order, blink first:

```js
await globe.extensions.remove("myname.hello-blink");
await globe.extensions.remove("myname.hello");
```

**If something is wrong, the console tells it:**

* `Extension "myname.hello-blink" requires "myname.hello" ^1.0.0, which is not added` - hello isn't added, blink isn't added too.

* `Extension "myname.hello-blink" requires "myname.hello" ^1.0.0, found 2.0.0` - hello of the other version is added.

* `Extension "myname.hello" is required by myname.hello-blink` - hello can't be removed while blink is there, remove blink first.

**The required extension itself instead of its id:**

`requires` can have the extension objects instead of the ids:

```ts
import hello from "@myname/openglobus-ext-hello";

export default defineExtension({
    id: "myname.hello-blink",
    ...
    requires: [hello],
    ...
});
```

Then the application adds only blink, and the host adds hello with it. When blink is removed, hello is removed too, if it was added only for blink. If the application has added hello already, the added one is used. The code of hello is put into `dist/index.js` of blink, so `@myname/openglobus-ext-hello` stays in `devDependencies`.

**Optional extensions:**

`optional` has the extensions the extension works with when they are added, but doesn't need them:

```ts
optional: { "myname.hello": "^1.0.0" },

activate(host: ExtensionHost) {
    if (host.has("myname.hello")) {
        ...
    }
}
```

When hello is added together with the extension, it is activated first. 

The official [entity-tree](https://github.com/openglobus/og-extensions/tree/main/packages/entity-tree) works so with the entity editor.
