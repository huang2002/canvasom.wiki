# ScrollView

```ts
interface ScrollEventData {
    deltaX: number;
    deltaY: number;
}

/**
 * Emits on the scroll view that is scrolling
 */
type ScrollEvent = Event<ScrollEventData>;

interface ScrollViewOptions extends NodeOptions {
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

class ScrollView extends Node {

    static defaults: Partial<ScrollViewOptions>;

    constructor(options: Readonly<ScrollViewOptions>);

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
