# Image

```ts
type Texture = HTMLImageElement | HTMLVideoElement | HTMLCanvasElement | ImageBitmap | OffscreenCanvas;
type ImageOptions = NodeOptions & Partial<{
    texture: Texture | null;
    width: number;
    height: number;
    srcX: number;
    srcY: number;
    srcWidth: number;
    srcHeight: number;
}>;
class Image extends Node implements Required<ImageOptions> {

    static defaults: ImageOptions;

    constructor(options?: Readonly<ImageOptions>);

    readonly tag = "image";

    /**
     * Computed destination size
     */
    readonly dstWidth: number;
    readonly dstHeight: number;

    texture: Texture | null;

    /**
     * If set zero(default), use the source size as the destination size
     */
    width: number;
    height: number;

    /**
     * Source position/size
     */
    srcX: number;
    srcY: number;
    srcWidth: number;
    srcHeight: number;

    protected _flexible: boolean;

    containsPoint(x: number, y: number): boolean;

    protected _compute(): void;
    protected _render(context: CanvasRenderingContext2D): void;
}
```
