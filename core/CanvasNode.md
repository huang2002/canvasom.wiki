# CanvasNode

```ts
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
    target: CanvasNode<any>;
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
 * Type map of events on canvas nodes.
 */
type CanvasNodeEvents = {
    pointerstart: CanvasPointerStartEvent;
    pointermove: CanvasPointerMoveEvent;
    pointerend: CanvasPointerEndEvent;
    click: CanvasClickEvent;
    wheel: CanvasWheelEvent;
};

/**
 * Type of offset mode of canvas nodes.
 * 'relative' - Relative to the parent node.
 * 'absolute' - Relative to the root node.
 */
type CanvasNodeOffsetMode = 'relative' | 'absolute';

/**
 * Type of options of {@link CanvasNode}.
 */
type CanvasNodeOptions<Events extends CanvasNodeEvents> = Partial<{
    /**
     * The unique identity of the node.
     * @default ''
     */
    id: string;
    /**
     * The class names of the node.
     * @default []
     */
    classNames: string[];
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
     * The offset of this node.
     * @default new Vector(offsetX, offsetY)
     */
    offset: Vector;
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
     * @default options.stretch
     */
    stretchX: number | null;
    /**
     * If this is a number, the height of the node
     * will be adjusted before update so that
     * `thisBounds.height / parentBounds.height === stretchY`.
     * @default options.stretch
     */
    stretchY: number | null;
    /**
     * Default value of `stretchX` and `stretchY`.
     * @default null
     */
    stretch: number | null;
    /**
     * The positioning mode of this node.
     * (Controls how `offset` functions.)
     * @default 'relative'
     */
    offsetMode: CanvasNodeOffsetMode;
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
     * Whether to skip update when the node is invisible.
     * @default true
     */
    smartUpdate: boolean;
    /**
     * Add a few event listeners by providing a dict.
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
    listeners: Partial<EventListeners<Events>>;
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
     * The absolute position of the node.
     * (Relative to the root; updated internally.)
     */
    readonly position: Vector;

    /**
     * The bounds of this node.
     */
    readonly bounds: Bounds;

    /**
     * The tag name of the node.
     * @default ''
     */
    readonly tag: string;

    /**
     * The unique identity of the node.
     * @default ''
     */
    id: string;

    /**
     * The class names of the node.
     * @default []
     */
    classNames: string[];

    /**
     * The offset of this node.
     */
    offset: Vector;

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
     * (Controls how `offset` functions.)
     * @default 'relative'
     */
    offsetMode: CanvasNodeOffsetMode;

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
     * Whether to skip update when the node is invisible.
     * @default true
     */
    smartUpdate: boolean;

    /**
     * The x offset in layout.
     * (This should be set by layout parent nodes.)
     * @default 0
     */
    layoutOffsetX: number;

    /**
     * The y offset in layout.
     * (This should be set by layout parent nodes.)
     * @default 0
     */
    layoutOffsetY: number;

    /**
     * Whether this is a root node.
     * (See {@link CanvasRoot}.)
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
     * A reference to the parent node.
     */
    get parentNode(): CanvasNode<Events> | null;

    /**
     * An array that contains the child nodes.
     */
    get childNodes(): readonly CanvasNode<Events>[];

    /**
     * Get `thisNode.offset.x`.
     */
    get offsetX(): number;

    /**
     * Set `thisNode.offset.x`.
     */
    set offsetX(offsetX: number);

    /**
     * Get `thisNode.offset.y`.
     */
    get offsetY(): number;

    /**
     * Set `thisNode.offset.y`.
     */
    set offsetY(offsetY: number);

    /**
     * Get computed style properties.
     * (This is automatically computed when updating,
     * from `this.style` and `parentNode.computedStyle`.)
     */
    get computedStyle(): CanvasStyle;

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
     * Remove a child node.
     */
    removeChild(node: CanvasNode<Events>): void;

    /**
     * Remove all child nodes.
     */
    clearChildNodes(): void;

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
     * Select a descendent node with specific id.
     * (Returns `null` if not found.)
     */
    selectId(id: string): CanvasNode<Events> | null;

    /**
     * Select descendent nodes with specific class name.
     */
    selectClass(className: string): CanvasNode<Events>[];

    /**
     * Select descendent nodes with specific tag name.
     */
    selectTag(tag: string): CanvasNode<Events>[];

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
     * A hook invoked after locating.
     */
    protected afterLocating?(timeStamp: number): void;

    /**
     * Locate the node.
     * (You can invoke this to re-locate nodes
     * whose positions are changed in `updateLayout` or `afterUpdate`
     * so that they will be rendered at newest positions.)
     */
    locate(timeStamp: number): void;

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
     * (equal to `!thisNode.noUpdate && Schedule.update(thisNode)`)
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
     * Returns the options for record creation.
     * (Remember to override this when declaring a subclass
     * with extended options.)
     */
    getRecordOptions(): NodeRecordOptions;

    /**
     * Returns a record object that can be used to serialize this node.
     * (Invokes `this.getRecordOptions` internally.)
     */
    toRecord(): NodeRecord;
}
```
