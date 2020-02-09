# Rect

```ts
interface RectOptions extends ShapeOptions {
    width: number;
    height: number;
    radius?: number;
}

class Rect extends Shape {

    static defaults: Partial<RectOptions>;

    constructor(options: Readonly<RectOptions>);

    readonly tag = "rect";

    width: number;
    height: number;

    /**
     * The corner radius
     * (negative radius results in concave corners)
     */
    radius: number;

}
```
