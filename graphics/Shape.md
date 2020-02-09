# Shape

```ts
type ShapeOptions = NodeOptions & Partial<{
    closePath: boolean;
    clipPath: boolean;
}>;

abstract class Shape extends Node implements Required<ShapeOptions> {

    static defaults: ShapeOptions;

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
     */
    abstract path(context: CanvasRenderingContext2D): void;

}
```
