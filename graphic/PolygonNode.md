# PolygonNode

```ts
/**
 * Type of options of {@link PolygonNode}.
 */
type PolygonNodeOptions<Events extends CanvasNodeEvents> = (ShapeNodeOptions<Events> & Partial<{
    /**
     * The vertices of the polygon.
     * (If the given array starts with a number, then the array
     * will be transformed by `Vertices.fromNumbers`.)
     */
    vertices: Vector[] | number[];
    /**
     * @override ShapeNodeOptions.closePath
     * @default true
     */
    closePath: boolean;
}>);

/**
 * Class of polygon nodes.
 * (You can set `closePath` to `false` to create polylines.)
 */
class PolygonNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends ShapeNode<Events> {

    /**
     * Constructor of {@link PolygonNode}.
     */
    constructor(options?: PolygonNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

    /**
     * The origin offset of the polygon.
     * (Updated internally when vertices change.)
     */
    readonly originOffset: Vector;

    /**
     * @override ShapeNode.closePath
     * @default true
     */
    closePath: boolean;

    /**
     * Get the vertices of the polygon.
     * (Set them using `updateVertices`.)
     */
    get vertices(): readonly Vector[];

    /**
     * Update the vertices of the polygon.
     */
    updateVertices(vertices: Vector[]): void;

    /**
     * @override ShapeNode.path
     */
    path(context: CanvasRenderingContext2D): void;

    /**
     * @override ShapeNode.containsPoint
     */
    containsPoint(x: number, y: number): boolean;

    /**
     * @override ShapeNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
