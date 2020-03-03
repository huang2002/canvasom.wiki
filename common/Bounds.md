# Bounds

```ts
class Bounds {

    top: number;
    right: number;
    bottom: number;
    left: number;
    width: number;
    height: number;

    /**
     * Reset the bounds at the given position
     */
    init(x: number, y: number): void;

    /**
     * Move the bounds by (dx, dy)
     */
    move(dx: number, dy: number): void;

    /**
     * Move the bounds to (x, y)
     */
    moveTo(x: number, y: number): void;

    /**
     * Adjust the bounds to contain the bounds of the given canvas nodes
     */
    contain(nodes: Node[]): void;

    /**
     * Tells whether the given position is inside the bounds
     */
    containsPoint(x: number, y: number): boolean;

    /**
     * Tells whether the given bounds overlaps this bounds
     */
    overlaps(bounds: Bounds): boolean;

}
```
