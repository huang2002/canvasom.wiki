# Flow

```ts
type FlowDirection = 'x' | 'y';
type FlowOptions = NodeOptions & Partial<{
    direction: FlowDirection;
}>;

/**
 * A type of container whose child nodes
 * are placed one by one
 */class Flow extends Node implements Required<FlowOptions> {

    static defaults: FlowOptions;

    constructor(options?: Readonly<FlowOptions>);

    readonly tag = "flow";

    /**
     * The direction in which child
     * nodes should be aligned
     */
    direction: FlowDirection;

    protected _flexible: boolean;

    containsPoint(x: number, y: number): boolean;

    protected _align(): void;
    protected _render(context: CanvasRenderingContext2D): void;
}
```
