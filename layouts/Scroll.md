# Scroll

```ts
interface ScrollEventData {
    deltaX: number;
    deltaY: number;
}

/**
 * The mode that tells how to interact with the scroll view
 * - 'wheel' - using `wheel` events
 * - 'drag' - using pointer events
 * - 'both' - both `wheel` events and pointer events
 * @default 'both'
 */type ScrollMode = 'wheel' | 'drag' | 'both';

/**
 * Emits on the scroll view that is scrolling
 * (event type: 'scroll')
 */type ScrollEvent = Event<ScrollEventData>;
interface ScrollOptions extends NodeOptions {
    horizontal?: boolean;
    vertical?: boolean;
    width: number;
    height: number;
    offsetWidth?: number;
    offsetHeight?: number;
    scrollMode?: ScrollMode;
    pixelScale?: number;
    lineScale?: number;
    pageScale?: number;
}

/**
 * The class of scroll view containers
 */class Scroll extends Node implements Required<ScrollOptions> {

    static defaults: Partial<ScrollOptions>;

    constructor(options: Readonly<ScrollOptions>);

    readonly tag = "scroll";

    /**
     * Current scrolling offset
     */
    readonly offsetX: number;
    readonly offsetY: number;

    /**
     * Whether the view can scroll horizontally/vertically
     * @default false (both)
     */
    horizontal: boolean;
    vertical: boolean;

    /**
     * The view size
     * (this affects the scrolling boundary)
     */
    width: number;
    height: number;

    /**
     * The content size
     * (also affects the scrolling boundary)
     */
    offsetWidth: number;
    offsetHeight: number;

    /**
     * The scroll mode (see type definition above)
     */
    scrollMode: ScrollMode;

    /**
     * The scrolling scale of different scrolling modes
     * (applied according to `event.deltaMode`)
     */
    pixelScale: number;
    lineScale: number;
    pageScale: number;

    protected _flexible: boolean;

    protected _compute(): void;

    containsPoint(x: number, y: number): boolean;

    protected _render(context: CanvasRenderingContext2D): void;

    scrollBy(deltaX: number, deltaY: number): void;
    scrollTo(x: number, y: number): void;
}
```
