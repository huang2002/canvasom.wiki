# ScrollNode

```ts
/**
 * Type of interaction modes of scroll nodes.
 */
type ScrollMode = 'drag' | 'wheel' | 'both';

/**
 * Type of scroll direction.
 */
type ScrollDirection = 'none' | 'x' | 'y' | 'both';

/**
 * Type of options of {@link ScrollNode}.
 */
type ScrollNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * Scrollable width.
     * @default 0
     */
    scrollWidth: number;
    /**
     * Scrollable height.
     * @default 0
     */
    scrollHeight: number;
    /**
     * The interaction mode.
     * @default Utils.Constants.SUPPORTS_TOUCH_EVENTS ? 'drag' : 'wheel'
     */
    mode: ScrollMode;
    /**
     * Scrolling direction.
     * (This only restricts event-triggered scroll.)
     * @default 'none'
     */
    direction: ScrollDirection;
    /**
     * The root node.
     * (This influences the listening of pointer events.
     * So, it's recommended to pass your canvas root here.)
     * @default this
     */
    root: CanvasNode<Events>;
    /**
     * Scroll scale of pixels.
     * @default 1
     */
    pixelScale: number;
    /**
     * Scroll scale of lines.
     * @default 25
     */
    lineScale: number;
    /**
     * Scroll scale of pages.
     * @default 300
     */
    pageScale: number;
    /**
     * The modifier used to shift
     * direction of wheel events.
     * @default 'Shift'
     */
    shiftModifier: string | null;
}>);

/**
 * Class of container nodes that act like scrollable views.
 */
class ScrollNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link ScrollNode}.
     */
    constructor(options?: ScrollNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag = "scroll";

    /**
     * Scrollable width.
     * @default 0
     */
    scrollWidth: number;

    /**
     * Scrollable height.
     * @default 0
     */
    scrollHeight: number;

    /**
     * The interaction mode.
     * @default Utils.Constants.SUPPORTS_TOUCH_EVENTS ? 'drag' : 'wheel'
     */
    readonly mode: ScrollMode;

    /**
     * Scrolling direction.
     * (This only restricts event-triggered scroll.)
     * @default 'none'
     */
    direction: ScrollDirection;

    /**
     * The root node.
     * (This influences the listening of pointer events.
     * So, it's recommended to pass your canvas root here.)
     * @default this
     */
    readonly root: CanvasNode<Events>;

    /**
     * Scroll scale of pixels.
     * @default 1
     */
    pixelScale: number;

    /**
     * Scroll scale of lines.
     * @default 25
     */
    lineScale: number;

    /**
     * Scroll scale of pages.
     * @default 300
     */
    pageScale: number;

    /**
     * The modifier used to shift
     * direction of wheel events.
     * @default 'Shift'
     */
    shiftModifier: string | null;

    /**
     * @override CanvasNode.interactive
     * @default true
     */
    interactive: boolean;

    /**
     * Get current scroll x.
     */
    get scrollX(): number;

    /**
     * Get current scroll y.
     */
    get scrollY(): number;

    /**
     * Scroll the view by specific amount.
     */
    scrollBy(dx: number, dy: number): void;

    /**
     * Scroll the view to specific position.
     */
    scrollTo(x: number, y: number): void;

    /**
     * @override CanvasNode.updateLayout
     */
    protected updateLayout(timeStamp: number): void;

    /**
     * Attach event listeners.
     */
    attachListeners(): void;

    /**
     * Detach event listeners.
     */
    detachListeners(): void;
}
```
