# CanvasNode

```ts
/**
 * Type of options of `CanvasNode.animate`
 * and `CanvasNode.animateStyle`.
 */
interface AnimateOptions<TargetType extends {}> {
    /**
     * The key of the property to animate.
     * (The property value must be a number.)
     */
    key: keyof TargetType;
    /**
     * Start value.
     * @default thisNode[key]
     */
    from?: number;
    /**
     * End value.
     */
    to: number;
    /**
     * Duration of animation. (ms)
     * @default 1000
     */
    duration?: number;
    /**
     * The timing function to use.
     * @default Timing.linear
     */
    timing?: TimingFunction;
    /**
     * The root node of this node.
     * (When this is available,
     * `root.updateAndRender` will be invoked
     * on animation update.)
     * @default this.getRoot()
     */
    root?: CanvasRoot;
    /**
     * Start timeStamp.
     * @default Schedule.getTimeStamp()
     */
    timeStamp?: number;
    /**
     * Addition callback.
     */
    callback?: AnimationCallback;
}

/**
 * Type of data of pinter events on canvas nodes.
 */
interface CanvasPointerEventData {
    /**
     * Pointer id.
     */
    id: number;
    /**
     * The x-offset of the pointer in current view.
     */
    x: number;
    /**
     * The y-offset of the pointer in current view.
     */
    y: number;
    /**
     * The interaction target.
     */
    target: CanvasNode;
    /**
     * The original DOM event.
     */
    rawEvent: MouseEvent | TouchEvent;
}

/**
 * Emits when pointer interactions start.
 */
type CanvasPointerStartEvent = Event<'pointerstart', CanvasPointerEventData>;

/**
 * Emits when pointers move.
 */
type CanvasPointerMoveEvent = Event<'pointermove', CanvasPointerEventData>;

/**
 * Emits when pointer interactions end.
 */
type CanvasPointerEndEvent = Event<'pointerend', CanvasPointerEventData>;

/**
 * Emits when a click interaction is detected.
 */
type CanvasClickEvent = Event<'click', CanvasPointerEventData>;

/**
 * Type of pointer events on canvas nodes.
 */
type CanvasPointerEvent = (CanvasPointerStartEvent | CanvasPointerMoveEvent | CanvasPointerEndEvent | CanvasClickEvent);

/**
 * Type of data of wheel events on canvas nodes.
 */
type CanvasWheelEventData = CanvasPointerEventData & {
    /**
     * Delta x in canvas view.
     */
    deltaX: number;
    /**
     * Delta y in canvas view.
     */
    deltaY: number;
    /**
     * Delta mode derived from original DOM event.
     */
    deltaMode: number;
    /**
     * The original DOM event.
     */
    rawEvent: WheelEvent;
};

/**
 * Type of wheel events on canvas nodes.
 */
type CanvasWheelEvent = Event<'wheel', CanvasWheelEventData>;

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
 * Type map of events on canvas nodes.
 */
type CanvasNodeEvents = {
    pointerstart: CanvasPointerStartEvent;
    pointermove: CanvasPointerMoveEvent;
    pointerend: CanvasPointerEndEvent;
    click: CanvasClickEvent;
    wheel: CanvasWheelEvent;
    scroll: CanvasScrollEvent;
};

/**
 * Type of position parameters of canvas nodes.
 * 'relative' - Relative to the parent node.
 * 'absolute' - Relative to the root node.
 */
type CanvasNodePosition = 'relative' | 'absolute';

/**
 * Type of options of {@link CanvasNode}.
 */
type CanvasNodeOptions<Events extends CanvasNodeEvents> = Partial<{
    /**
     * The x-offset of this node.
     * @default 0
     */
    offsetX: number;
    /**
     * The y-offset of this node.
     * @default 0
     */
    offsetY: number;
    /**
     * Set `bounds.width`.
     */
    boundsWidth: number;
    /**
     * Set `bounds.height`.
     */
    boundsHeight: number;
    /**
     * If this is a number, the width of the node
     * will be adjusted before update so that
     * `thisBounds.width / parentBounds.width === stretchX`.
     * @default null
     */
    stretchX: number | null;
    /**
     * If this is a number, the height of the node
     * will be adjusted before update so that
     * `thisBounds.height / parentBounds.height === stretchY`.
     * @default null
     */
    stretchY: number | null;
    /**
     * The positioning mode of this node.
     * @default 'relative'
     */
    position: CanvasNodePosition;
    /**
     * Whether the node should be rendered.
     * @default true
     */
    visible: boolean;
    /**
     * Whether the node is interactive.
     * @default false
     */
    interactive: boolean;
    /**
     * Whether to skip to child nodes directly
     * when detecting interaction target.
     * @default false
     */
    penetrable: boolean;
    /**
     * The style of the node.
     * @default {}
     */
    style: Partial<CanvasStyle>;
    /**
     * Whether the node should be updated.
     * @default false
     */
    noUpdate: boolean;
    /**
     * Set a few event listeners.
     * (eventName -> listener | listenerRecord)
     * @example
     * ```js
     * COM.create(COM.RectNode, {
     *     // ...
     *     listeners: {
     *         click: clickListener, // listener
     *         pointerstart: { // listenerRecord
     *             listener: pointerStartListener,
     *             once: true,
     *         },
     *     },
     * });
     * ```
     */
    listeners: Partial<Utils.EventListeners<Events>>;
}>;
/**
 * Class of canvas object nodes.
 * (This is the base class of all other nodes;
 * you can also use this type of node
 * as pure containers to group other nodes.)
 */
class CanvasNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends EventEmitter<Events> {

    /**
     * Constructor of {@link CanvasNode}.
     */
    constructor(options?: CanvasNodeOptions<Events>);

    /**
     * The bounds of this node.
     */
    readonly bounds: Bounds;

    /**
     * The x-offset of this node.
     * @default 0
     */
    offsetX: number;

    /**
     * The y-offset of this node.
     * @default 0
     */
    offsetY: number;

    /**
     * If this is a number, the width of the node
     * will be adjusted before update so that
     * `thisBounds.width / parentBounds.width === stretchX`.
     * @default null
     */
    stretchX: number | null;

    /**
     * If this is a number, the height of the node
     * will be adjusted before update so that
     * `thisBounds.height / parentBounds.height === stretchY`.
     * @default null
     */
    stretchY: number | null;

    /**
     * The positioning mode of this node.
     * @default 'relative'
     */
    position: CanvasNodePosition;

    /**
     * Whether the node should be rendered.
     * @default true
     */
    visible: boolean;
    /**
     * Whether the node is interactive.
     * @default false
     */
    interactive: boolean;

    /**
     * Whether to skip to child nodes directly
     * when detecting interaction target.
     * @default false
     */
    penetrable: boolean;

    /**
     * The style of the node.
     * @default {}
     */
    style: Partial<CanvasStyle>;

    /**
     * Whether the node should be updated.
     * @default false
     */
    noUpdate: boolean;

    /**
     * Whether this is a root node.
     * (Root nodes can not have parent nodes.)
     */
    protected isRoot: boolean;

    /**
     * Whether the child nodes should be updated automatically.
     * @default false
     */
    protected noChildUpdate: boolean;

    /**
     * Whether the child nodes should be rendered automatically.
     * @default false
     */
    protected noChildRender: boolean;

    /**
     * The x offset in layout.
     * (This should be set by layout parent nodes.)
     * @default 0
     */
    protected layoutOffsetX: number;

    /**
     * The y offset in layout.
     * (This should be set by layout parent nodes.)
     * @default 0
     */
    protected layoutOffsetY: number;

    /**
     * A reference to the parent node.
     */
    get parentNode(): CanvasNode<Events> | null;

    /**
     * An array that contains the child nodes.
     */
    get childNodes(): readonly CanvasNode<Events>[];

    /**
     * The absolute x-offset of this node.
     */
    get x(): number;

    /**
     * The absolute y-offset of this node.
     */
    get y(): number;

    /**
     * Get computed style properties.
     * (This is automatically computed when updating,
     * from `this.style` and `parentNode.computedStyle`.)
     */
    get computedStyle(): CanvasStyle;

    /**
     * @see CanvasNodeOptions.listeners
     */
    setListeners(listeners: Partial<Utils.EventListeners<Events>>): void;

    /**
     * Get the root node.
     * (Returns `null` if not available.)
     */
    getRoot(): CanvasRoot<Events> | null;

    /**
     * Returns `(node === this) ||
     * (node.parentNode && this.containsChild(node.parentNode))`.
     */
    containsChild(node: CanvasNode<Events>): boolean;

    /**
     * Removes a child node.
     */
    removeChild(node: CanvasNode<Events>): void;

    /**
     * Append a new child node.
     */
    appendChild(node: CanvasNode<Events>): this;

    /**
     * Replace an old child node with a new one.
     */
    replaceChild(oldNode: CanvasNode<Events>, newNode: CanvasNode<Events>): this;

    /**
     * Insert a new child node before the reference one.
     */
    insertBefore(referenceNode: CanvasNode<Events> | null, newNode: CanvasNode<Events>): this;

    /**
     * Emit an event on this node
     * and repeat on child nodes.
     */
    broadcast(event: Utils.ValueType<Events>): this;

    /**
     * A hook invoked right after automatic stretch
     * and before any other update.
     * (optional)
     */
    protected beforeUpdate?(timeStamp: number): void;

    /**
     * A hook invoked during updating.
     * (optional; typically used to update layout)
     */
    protected updateLayout?(timeStamp: number): void;

    /**
     * A hook invoked after update finishes.
     * (optional)
     */
    protected afterUpdate?(timeStamp: number): void;

    /**
     * Update this node synchronously following the procedures below:
     * 1. Automatically stretch according to `this.stretch`;
     * 2. Invoke `beforeUpdate` on this node and child nodes;
     * 3. Update layout:
     *     - Compute layout of this node;
     *     - Invoke `updateLayout` on this node;
     *     - repeat on child nodes;
     * 4. Invoke `afterUpdate` on this node and child nodes.
     */
    updateSync(timeStamp: number): void;

    /**
     * Update this node asynchronously.
     * (equal to `Schedule.update(thisNode)`)
     */
    update(): void;

    /**
     * Render the content of this node.
     * (Remember to restore the transform states
     * of rendering context if you have changed them
     * in your implemention code.)
     */
    protected renderSelf?(renderer: Renderer): void;

    /**
     * Render the node and its child nodes synchronously.
     * (Invokes {@link renderSelf} internally.)
     */
    renderSync(renderer: Renderer): void;

    /**
     * Returns `true` if (x, y) is inside the bounds of this node.
     * (You can override this to achieve more precise detection.)
     */
    containsPoint(x: number, y: number): boolean;

    /**
     * Animate specific property.
     */
    animate(options: AnimateOptions<this>): Animation;
}
```
