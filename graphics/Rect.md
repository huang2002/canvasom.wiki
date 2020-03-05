# Rect

```ts
interface RectOptions extends ShapeOptions {
    width: number;
    height: number;
    radius?: number;
}
class Rect extends Shape implements Required<RectOptions> {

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

    protected _compute(): void;

    path(context: CanvasRenderingContext2D): void;
}
```
