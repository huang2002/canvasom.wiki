# Sector

```ts
interface SectorOptions extends ShapeOptions {
    startAngle?: number;
    endAngle?: number;
    radius: number;
    anticlockwise?: boolean;
}
class Sector extends Shape implements Required<SectorOptions> {

    static defaults: Partial<SectorOptions>;

    constructor(options: Readonly<SectorOptions>);

    readonly tag = "sector";

    startAngle: number;
    endAngle: number;
    radius: number;

    /**
     * @default false
     */
    anticlockwise: boolean;

    protected _compute(): void;

    path(context: CanvasRenderingContext2D): void;
}
```
