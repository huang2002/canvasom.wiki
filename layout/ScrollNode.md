# ScrollNode

```ts
/**
 * Type of data of scroll event.
 */
interface CanvasScrollEventData {
    /**
     * Scroll x. (clamped)
     */
    deltaX: number;
    /**
     * Scroll y. (clamped)
     */
    deltaY: number;
}

/**
 * Type of scroll events on canvas nodes.
 */
type CanvasScrollEvent = Event<'scroll', CanvasScrollEventData>;

/**
 * Type map of events on scroll nodes.
 */
interface ScrollNodeEvents extends CanvasNodeEvents {
    scroll: CanvasScrollEvent;
}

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
type ScrollNodeOptions<Events extends ScrollNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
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
     * The node that holds event listeners.
     * @default options.root ?? this
     */
    eventRoot: CanvasNode<any>;
    /**
     * The node that should be updated on scrolling.
     * (Set this to null to disable automatic update.)
     * @default options.root
     */
    updateRoot: CanvasNode<any> | null;
    /**
     * The root node that should be rerendered on scrolling.
     * (Set this to null to disable automatic rerender.)
     * @default options.root
     */
    renderRoot: CanvasRoot<any> | null;
    /**
     * Default value of `eventRoot`, `updateRoot` and `renderRoot`.
     * @default null
     */
    root: CanvasRoot<any> | null;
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
     * @override CanvasNodeOptions.interactive
     * @default true
     */
    interactive: boolean;
}>);

/**
 * Class of container nodes that act like scrollable views.
 */
class ScrollNode<Events extends ScrollNodeEvents = ScrollNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link ScrollNode}.
     */
    constructor(options?: ScrollNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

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
     * The node that holds event listeners.
     * @default options.root ?? this
     */
    readonly eventRoot: CanvasNode<any>;

    /**
     * The root node that should be updated on scrolling.
     * (Set this to null to disable automatic update.)
     * @default options.root
     */
    updateRoot: CanvasNode<any> | null;

    /**
     * The root node that should be rerendered on scrolling.
     * (Set this to null to disable automatic rerender.)
     * @default options.root
     */
    renderRoot: CanvasRoot<any> | null;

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

    /**
     * @override CanvasNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
