# ArcNode

```ts
/**
 * Type of options of {@link ArcNode}.
 */
type ArcNodeOptions<EventType extends CanvasNodeEvent> = (ShapeNodeOptions<EventType> & Partial<{
    /**
     * The start angle of the arc. (radian)
     * @default 0
     */
    startAngle: number;
    /**
     * The end angle of the arc. (radian)
     * @default Utils.Constants.TWO_PI
     */
    endAngle: number;
    /**
     * The radius of the arc.
     * @default 0
     */
    radius: number;
    /**
     * Whether the direction is clockwise,
     * from `startAngle` to `endAngle`.
     * @default false
     */
    clockwise: boolean;
}>);

/**
 * Class of arc nodes. (or circle nodes)
 */
class ArcNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends ShapeNode<EventType> {

    /**
     * Constructor of {@link ArcNode}.
     */
    constructor(options?: ArcNodeOptions<EventType>);

    /**
     * The start angle of the arc. (radian)
     * @default 0
     */
    startAngle: number;

    /**
     * The end angle of the arc. (radian)
     * @default Utils.Constants.TWO_PI
     */
    endAngle: number;

    /**
     * The radius of the arc.
     * @default 0
     */
    radius: number;

    /**
     * Whether the direction is clockwise,
     * from `startAngle` to `endAngle`.
     * @default false
     */
    clockwise: boolean;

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
