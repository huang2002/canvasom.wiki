# Center

```ts
type CenterDirection = 'x' | 'y' | 'both';
type CenterOptions = NodeOptions & Partial<{
    direction: CenterDirection;
    width: number;
    height: number;
}>;

/**
 * A type of container that centers its child nodes
 */class Center extends Node implements Required<CenterOptions> {

    static defaults: CenterOptions;

    constructor(options?: Readonly<CenterOptions>);

    readonly tag = "center";

    /**
     * The direction in which child
     * nodes should be centered
     */
    direction: CenterDirection;

    /**
     * The container size
     */
    width: number;
    height: number;

    protected _flexible: boolean;

    containsPoint(x: number, y: number): boolean;

    protected _align(): void;
    protected _render(context: CanvasRenderingContext2D): void;
}
```
