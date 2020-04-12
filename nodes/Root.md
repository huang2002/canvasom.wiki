# Root

```ts
interface PointerEventData {
    /**
     * The pointer id
     * (native touch identifier for touch-caused events
     * and `event.button` for mouse-caused events)
     */
    id: number;
    /**
     * The position where this event happened
     * (in canvas coordinates where the node is)
     */
    x: number;
    y: number;
    /**
     * The timestamp when the event happened
     * (equals the `timeStamp` property of corresponding native event)
     */
    timeStamp: number;
    /**
     * Whether the pointer hits the target
     * (unlike that in DOM, the same series of pointer events(`pointerdown`,
     * `pointermove`, `pointerup`) always share the same target, which is
     * the one of `pointerdown` event, so that some interaction can be
     * easier to handle, but when you need to find out whether the pointer
     * is still in the same node, you have to check this property)
     */
    hit: boolean;
}

/**
 * Pointer events are emitted on nodes which are supposed to
 * interact with the pointer(mouse/touch), like those in DOM.
 * (You must set `interactive` properties to true on a node and
 * all its parent nodes to let it receive related pointer events;
 * the `target` of pointer events should always exists)
 *
 * Currently supported types of pointer events:
 * - pointerdown
 * - pointermove
 * - pointerup
 * - wheel
 * - click
 *
 * @example
 * ```js
 * node.addListener('pointerdown', event => {
 *     console.log('pointerdown', event);
 * });
 * ```
 */type PointerEvent = Event<PointerEventData>;
interface WheelEventData extends PointerEventData {
    /**
     * All these properties are equal to their
     * counterparts on corresponding native event
     */
    deltaX: number;
    deltaY: number;
    deltaZ: number;
    deltaMode: number;
}

/**
 * A wrapper for native wheel events
 */type WheelEvent = Event<WheelEventData>;
type RootOptions = NodeOptions & Partial<{
    canvas: HTMLCanvasElement;
    width: number;
    height: number;
    sizing: SizingStrategy | null;
    sizingDelay: number;
    margin: number;
}>;
class Root extends Node implements Required<RootOptions> {

    static defaults: RootOptions;

    /**
     * The options used when invoking `element.addEventListener`
     * @defaults { passive: true }
     */
    static eventOptions: AddEventListenerOptions;

    constructor(options?: Readonly<RootOptions>);

    readonly tag = "root";

    /**
     * The canvas and its context used by the root when composing
     * (The canvas can be passed as an option, and the context
     * will be automatically created in the constructor; You must
     * append the canvas to your document in order to display it
     * if it is not contained in the document)
     */
    readonly canvas: HTMLCanvasElement;
    readonly context: CanvasRenderingContext2D;

    /**
     * The sizing delay passed to `Utils.debounce` when the resize
     * listener is created and attached.
     */
    readonly sizingDelay: number;

    /**
     * The resize listener used internally
     */
    readonly resize: () => void;

    /**
     * A `pointerdown` event record (id -> event)
     * (after a `pointerup` event happens, its
     * corresponding `pointerdown` event will be deleted)
     */
    readonly pointerInit: Map<number, PointerEvent>;

    /**
     * The design size of the canvas
     * (used by sizing strategy and may be adjusted by it)
     */
    width: number;
    height: number;

    /**
     * The sizing strategy used to instruct the resizing
     * (the sizing is based on the bounding client rect
     * of the parent node of the canvas; sizing will be
     * skipped if the canvas have no parent node)
     */
    sizing: SizingStrategy | null;

    /**
     * The margin of the canvas (used by sizing strategy)
     */
    margin: number;

    containsPoint(x: number, y: number): boolean;

    protected _compute(): void;
    protected _render(context: CanvasRenderingContext2D): void;

    /**
     * Compose the content of the root synchronously
     * (this method will be invoked asynchronously and
     * automatically whenever the child nodes changed;
     * if you have to compose the content synchronously,
     * remember to invoke `compute` first to update the
     * node states synchronously and unmark this root
     * using `Schedule.unmark` to avoid extra compution)
     */
    compose(): void;

    /**
     * Attach/Detach pointer event listeners synchronously
     * (the listeners will be automatically attached when
     * the `interactive` property is set to true, but they
     * won't be automatically detached; when you detach
     * the listeners, `interactive` will be set to false)
     */
    attachListeners(): void;
    detachListeners(): void;
}
```
