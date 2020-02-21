# Scroll

```ts
interface ScrollEventData {
    deltaX: number;
    deltaY: number;
}

/**
 * Emits on the scroll view that is scrolling
 */
type ScrollEvent = Event<ScrollEventData>;

interface ScrollOptions extends NodeOptions {
    horizontal?: boolean;
    vertical?: boolean;
    width: number;
    height: number;
    offsetWidth?: number;
    offsetHeight?: number;
    pixelScale?: number;
    lineScale?: number;
    pageScale?: number;
}

/**
 * The class of scroll view containers
 */
class Scroll extends Node {

    static defaults: Partial<ScrollOptions>;

    constructor(options: Readonly<ScrollOptions>);

    readonly tag = "scrollview";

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
     * The scrolling scale of different scrolling modes
     * (applied according to `event.deltaMode`)
     */
    pixelScale: number;
    lineScale: number;
    pageScale: number;

    scrollBy(deltaX: number, deltaY: number): void;
    scrollTo(x: number, y: number): void;

}
```
