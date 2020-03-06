# Align

```ts
type AlignPositionX = 'left' | 'center' | 'right';
type AlignPositionY = 'top' | 'middle' | 'bottom';
type AlignDirection = 'x' | 'y' | 'both';
type AlignOptions = NodeOptions & Partial<{
    positionX: AlignPositionX;
    positionY: AlignPositionY;
    direction: AlignDirection;
    width: number;
    height: number;
}>;

/**
 * A type of container that aligns its
 * child nodes according to given options
 */class Align extends Node implements Required<AlignOptions> {

    static defaults: AlignOptions;

    constructor(options?: Readonly<AlignOptions>);

    readonly tag = "align";

    /**
     * The aligning positions
     * @defaults 'left'/'top'
     */
    positionX: AlignPositionX;
    positionY: AlignPositionY;

    /**
     * The direction in which child
     * nodes should be aligned
     * @default 'x'
     */
    direction: AlignDirection;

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
