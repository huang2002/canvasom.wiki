# Grid

```ts
type GridOptions = NodeOptions & Partial<{
    rows: number;
    columns: number;
    width: number;
    height: number;
}>;

/**
 * A type of container that aligns its
 * child nodes in a defined grid
 * (the `x/y` properties of each child node
 * will be regarded as the number of the
 * row/column where it should be; row/column
 * numbers start with zero)
 */class Grid extends Node implements Required<GridOptions> {

    static defaults: GridOptions;

    constructor(options?: Readonly<GridOptions>);

    readonly tag = "align";

    /**
     * The number of rows/columns
     */
    rows: number;
    columns: number;

    /**
     * The container size
     */
    width: number;
    height: number;

    protected _flexible: boolean;

    containsPoint(x: number, y: number): boolean;

    align(): void;

    protected _render(context: CanvasRenderingContext2D): void;
}
```
