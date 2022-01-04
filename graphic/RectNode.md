# RectNode

```ts
/**
 * Type of options of {@link RectNode}.
 */
type RectNodeOptions<EventType extends CanvasNodeEvent> = (ShapeNodeOptions<EventType> & Partial<{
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
}>);

/**
 * Class of rectangle nodes.
 */
class RectNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends ShapeNode<EventType> {

    /**
     * Constructor of {@link RectNode}.
     */
    constructor(options?: RectNodeOptions<EventType>);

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
     * @override CanvasNode.beforeUpdate
     */
    protected beforeUpdate(): void;

    /**
     * @override ShapeNode.path
     */
    path(context: CanvasRenderingContext2D): void;
}
```
