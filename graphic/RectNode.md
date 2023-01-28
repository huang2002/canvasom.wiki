# RectNode

```ts
/**
 * Type of options of {@link RectNode}.
 */
type RectNodeOptions<Events extends CanvasNodeEvents> = (ShapeNodeOptions<Events> & Partial<{
    /**
     * The width of the rectangle.
     * @default 0
     */
    width: number;
    /**
     * The height of the rectangle.
     * @default 0
     */
    height: number;
    /**
     * The radius of the corners.
     * (Try negative value!)
     * @default 0
     */
    radius: number;
    /**
     * Whether to set `width` and `height` to
     * `bounds.width` and `bounds.height` on update.
     * (Try this with stretch options!)
     * @default false
     */
    smartSize: boolean;
}>);

/**
 * Class of rectangle nodes.
 */
class RectNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends ShapeNode<Events> {

    /**
     * Constructor of {@link RectNode}.
     */
    constructor(options?: RectNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

    /**
     * The width of the rectangle.
     */
    width: number;

    /**
     * The height of the rectangle.
     */
    height: number;

    /**
     * The radius of the corners.
     * (Try negative value!)
     * @default 0
     */
    radius: number;

    /**
     * Whether to set `width` and `height` to
     * `bounds.width` and `bounds.height` on update.
     * (Try this with stretch options!)
     * @default false
     */
    smartSize: boolean;

    /**
     * @override CanvasNode.beforeUpdate
     */
    protected beforeUpdate(timeStamp: number): void;

    /**
     * @override ShapeNode.path
     */
    path(context: CanvasRenderingContext2D): void;

    /**
     * @override ShapeNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
