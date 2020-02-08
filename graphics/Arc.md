# Arc

```ts
/**
 * The interface of arc options
 */
interface ArcOptions extends ShapeOptions {
    startAngle?: number;
    endAngle?: number;
    radius: number;
    anticlockwise?: boolean;
}

/**
 * The class of arcs
 */
class Arc extends Shape {

    static defaults: Partial<ArcOptions>;

    constructor(options: Readonly<ArcOptions>);

    readonly tag = "arc";

    startAngle: number;
    endAngle: number;
    radius: number;
    anticlockwise: boolean;

}
```
