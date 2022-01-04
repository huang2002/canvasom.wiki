# SectorNode

```ts
/**
 * Type of options of {@link SectorNode}.
 */
type SectorNodeOptions<EventType extends CanvasNodeEvent> = (ShapeNodeOptions<EventType> & Partial<{
    /**
     * The start angle of the sector. (radian)
     * @default 0
     */
    startAngle: number;
    /**
     * The end angle of the sector. (radian)
     * @default 0
     */
    endAngle: number;
    /**
     * The radius of the sector.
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
 * Class of sector nodes.
 */
class SectorNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends ShapeNode<EventType> {

    /**
     * Constructor of {@link SectorNode}.
     */
    constructor(options?: SectorNodeOptions<EventType>);

    /**
     * The start angle of the sector. (radian)
     * @default 0
     */
    startAngle: number;

    /**
     * The end angle of the sector. (radian)
     * @default Utils.Constants.TWO_PI
     */
    endAngle: number;

    /**
     * The radius of the sector.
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
