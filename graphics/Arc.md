# Arc

```ts
interface ArcOptions extends ShapeOptions {
    startAngle?: number;
    endAngle?: number;
    radius: number;
    anticlockwise?: boolean;
}

class Arc extends Shape {

    static defaults: Partial<ArcOptions>;

    constructor(options: Readonly<ArcOptions>);

    readonly tag = "arc";

    startAngle: number;
    endAngle: number;
    radius: number;

    /**
     * @default false
     */
    anticlockwise: boolean;

}
```
