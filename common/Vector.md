# Vector

```ts
/**
 * Type of vector-like objects.
 */
interface VectorLike {

    /**
     * The x component of the vector.
     */
    x: number;

    /**
     * The y component of the vector.
     */
    y: number;
}

/**
 * The class of 2D vectors.
 */
class Vector {

    /**
     * Create a vector from a vector-like object.
     */
    static from(vector: VectorLike): Vector;

    /**
     * Constructor of {@link Vector}.
     */
    constructor();

    /**
     * Constructor of {@link Vector}.
     */
    constructor(x: number, y: number);

    /**
     * The x component of the vector.
     */
    x: number;

    /**
     * The y component of the vector.
     */
    y: number;

    /**
     * Get the norm of the vector.
     */
    get norm(): number;

    /**
     * Set the norm of the vector.
     */
    set norm(targetNorm: number);

    /**
     * Get a copy of this vector.
     */
    clone(): Vector;

    /**
     * Add (dx, dy) to the vector.
     */
    add(dx: number, dy: number): this;

    /**
     * Add the given vector to this vector.
     */
    addVector(vector: VectorLike): this;

    /**
     * Scale the vector.
     */
    scale(scale: number): this;

    /**
     * Scale the vector.
     */
    scale(scaleX: number, scaleY: number): this;

    /**
     * Scale the vector by providing a vector (scaleX, scaleY).
     */
    scaleVector(vector: VectorLike): this;

    /**
     * Rotate anticlockwisely by `rad`.
     */
    rotate(rad: number): this;

    /**
     * Rotate the vector by 90 degrees.
     * (Default direction: anticlockwise)
     */
    tangent(clockwise?: boolean): this;

    /**
     * Returns the dot production of `this` and `vector`.
     */
    dot(vector: VectorLike): number;

    /**
     * Returns the cross production of `this` and `vector`.
     */
    cross(vector: VectorLike): number;
}
```
