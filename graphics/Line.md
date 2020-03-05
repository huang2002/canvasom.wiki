# Line

```ts
interface LineOptions extends ShapeOptions {
    deltaX: number;
    deltaY: number;
    cross?: boolean;
}
class Line extends Shape implements Required<LineOptions> {

    static defaults: Partial<LineOptions>;

    constructor(options: Readonly<LineOptions>);

    readonly tag = "line";

    /**
     * When `cross` is false(default), the line
     * starts at position (x, y) and ends at
     * position (x + deltaX, y + deltaY); If `cross`
     * is set to true, the line will start at
     * position (x + deltaX, y) and ends at
     * position (x, y + deltaY). That is, `\` by
     * default and `/` if cross is set to true.
     */
    deltaX: number;
    deltaY: number;
    cross: boolean;

    protected _compute(): void;

    path(context: CanvasRenderingContext2D): void;
}
```
