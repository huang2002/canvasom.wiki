# Shape

```ts
type ShapeOptions = NodeOptions & Partial<{
    closePath: boolean;
    clipPath: boolean;
}>;
declare abstract class Shape extends Node implements Required<ShapeOptions> {

    static defaults: ShapeOptions;

    /**
     * Internal canvas
     */
    static readonly _canvas: HTMLCanvasElement;
    static readonly _context: CanvasRenderingContext2D;

    constructor(options?: Readonly<ShapeOptions>);

    /**
     * Whether to close the path of the shape
     */
    closePath: boolean;

    /**
     * Whether to clip the inner content using the path
     */
    clipPath: boolean;

    /**
     * Illustrate the path of the shape
     * (when implementing your custom shape, note that
     * the context will be automatically translated to
     * position (this.left, this.top). So, you illustrate
     * your path as if the shape were at position (0, 0).)
     */
    abstract path(context: CanvasRenderingContext2D): void;

    containsPoint(x: number, y: number): boolean;

    protected _render(context: CanvasRenderingContext2D): void;
}
```
