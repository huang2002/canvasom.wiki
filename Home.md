# Documentation of `canvasom`

> Canvas Object Model.

## Introduction

`canvasom` is a front-end library
that provides DOM-like APIs to create canvas object models:

```js
const renderer = new COM.Renderer({
    canvas: document.getElementById('canvas'),
    width: window.innerWidth,
    height: window.innerHeight,
});

const root = new COM.CanvasRoot({ renderer });

root.appendChild(
    COM.create(COM.AlignNode, {
        boundsWidth: root.width,
        boundsHeight: root.height,
        alignX: 'center',
        alignY: 'center',
    }, [
        COM.create(COM.TextNode, {
            content: 'hello world',
            style: {
                fillStyle: '#000',
                textAlign: 'center',
                textBaseline: 'middle',
            },
        }),
    ])
);

root.updateAndRender();
```

## API Reference

Read the API reference [here](API).

## Usage

### Via NPM

To use `canvasom` as a dependency, install it by executing:

```bash
npm install canvasom
```

and import the APIs like this:

```js
import { CanvasRoot } from "canvasom";

const root = new CanvasRoot();
```

### Via CDN

Alternatively, load it via CDN:

```html
<!-- via jsdelivr -->
<script type="text/javascript" crossorigin="anonymous" src="https://cdn.jsdelivr.net/npm/canvasom@<version here>/dist/canvasom.umd.min.js"></script>
<!-- via unpkg -->
<script type="text/javascript" crossorigin="anonymous" src="https://unpkg.com/canvasom@<version here>/dist/canvasom.umd.min.js"></script>
```

and access the APIs via the global namespace `COM`:

```js
const root = new COM.CanvasRoot();
```
