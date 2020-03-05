# Text

```ts
interface TextOptions extends NodeOptions {
    data: string;
    width?: number;
    height?: number;
    maxWidth?: number;
}
class Text extends Node implements Required<TextOptions> {

    static defaults: Partial<TextOptions>;

    constructor(options: Readonly<TextOptions>);

    readonly tag = "text";

    /**
     * The text content
     */
    data: string;

    /**
     * The bounds size of the text
     * (may affect text rendering position based
     * on `style.textAlign` and `style.textBaseline`)
     * @default 0
     */
    width: number;
    height: number;

    /**
     * The maximum width of the text
     * @defaults A very large number
     */
    maxWidth: number;

    protected _flexible: boolean;

    protected _compute(): void;
    protected _render(context: CanvasRenderingContext2D): void;
}
```
