# ShapeNode

```ts
/**
 * Type of options of {@link ShapeNode}.
 */
type ShapeNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * Whether to clip the content.
     * @default false
     */
    clipContent: boolean;
    /**
     * Whether to close the path automatically.
     * @default false
     */
    closePath: boolean;
}>);

/**
 * Class of shape nodes.
 */
declare abstract class ShapeNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Internal canvas.
     */
    static readonly _canvas: HTMLCanvasElement;

    /**
     * Internal context.
     */
    static readonly _context: CanvasRenderingContext2D;

    /**
     * Constructor of {@link ShapeNode}.
     */
    constructor(options?: ShapeNodeOptions<Events>);

    /**
     * Whether to clip the content to the path.
     * @default false
     */
    clipContent: boolean;

    /**
     * Whether to close the path automatically.
     * @default false
     */
    closePath: boolean;

    /**
     * Illustrates the path of the shape.
     * (Relative to `this.position`.)
     */
    abstract path(context: CanvasRenderingContext2D): void;

    /**
     * Returns `true` if (x, y) is in the path of the shape.
     * (Relative to `this.position`.)
     * @override CanvasNode.containsPoint
     */
    containsPoint(x: number, y: number): boolean;

    /**
     * @override CanvasNode.renderSelf
     */
    protected renderSelf(renderer: Renderer): void;

    /**
     * @override CanvasNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
