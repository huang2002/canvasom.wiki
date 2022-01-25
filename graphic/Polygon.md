# Polygon

```ts
/**
 * Type of options of {@link PolygonNode}.
 */
type PolygonNodeOptions<Events extends CanvasNodeEvents> = (ShapeNodeOptions<Events> & Partial<{
    /**
     * The vertices of the polygon.
     */
    vertices: VectorLike[];
}>);

/**
 * Class of polygonangle nodes.
 */
class PolygonNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends ShapeNode<Events> {

    /**
     * Constructor of {@link PolygonNode}.
     */
    constructor(options?: PolygonNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag = "polygon";

    /**
     * @override ShapeNode.closePath
     * @default true
     */
    closePath: boolean;

    /**
     * Get the vertices of the polygon.
     * (Set them using `updateVertices`.)
     */
    get vertices(): readonly VectorLike[];

    /**
     * Update the vertices of the polygon.
     */
    updateVertices(vertices: VectorLike[]): void;

    /**
     * @override ShapeNode.path
     */
    path(context: CanvasRenderingContext2D): void;
}
```
