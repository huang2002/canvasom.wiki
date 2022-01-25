# Vertices

```ts
/**
 * Vertex-related APIs.
 */
namespace Vertices {

    /**
     * Create vertices from a number array.
     * (Expect: [x0, y0, x1, y1, ...])
     */
    const fromArray: (array: number[]) => Vector[];

    /**
     * Create vertices of a regular polygon.
     * (Default start angle: `-Utils.Constants.HALF_PI`)
     */
    const createRegularPolygon: (edges: number, radius: number, startAngle?: number) => Vector[];

    /**
     * Create vertices of a star-like polygon.
     * (Default start angle: `Utils.Constants.HALF_PI`)
     */
    const createStar: (angles: number, innerRadius: number, outerRadius: number, startAngle?: number) => Vector[];

    /**
     * Create vertices of a rectangle.
     * (Default rotation: 0)
     */
    const createRectangle: (width: number, height: number, rotation?: number | undefined) => Vector[];
}
```
