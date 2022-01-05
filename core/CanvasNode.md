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
    target: CanvasNode;
    /**
     * The original DOM event.
     */
    rawEvent: MouseEvent | TouchEvent;
}

/**
 * Type of pointer events on canvas nodes.
 * - `pointerstart` - Emits when pointer interactions start.
 * - `pointermove` - Emits when pointers move.
 * - `pointerend` - Emits when pointer interactions end.
 * - `click` - Emits when a click interaction is detected.
 */
type CanvasPointerEvent = (Event<'pointerstart', CanvasPointerEventData> | Event<'pointermove', CanvasPointerEventData> | Event<'pointerend', CanvasPointerEventData> | Event<'click', CanvasPointerEventData>);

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
 * Type of events on canvas nodes.
 */
type CanvasNodeEvent = (CanvasPointerEvent | CanvasWheelEvent);

/**
 * Type of position parameters of canvas nodes.
 * 'relative' - Relative to the parent node.
 * 'absolute' - Relative to the root node.
 */
type CanvasNodePosition = 'relative' | 'absolute';

/**
 * Type of options of {@link CanvasNode}.
 */
type CanvasNodeOptions<EventType extends CanvasNodeEvent> = Partial<{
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
     * The positioning mode of this node.
     * @default 'relative'
     */
    position: CanvasNodePosition;
    /**
     * Whether the node should be rendered.
     * @default true
     */
    visibility: boolean;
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
     * COM.create(COM.Rect, {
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
    listeners: Partial<Utils.EventListeners<EventType>>;
}>;
/**
 * Class of canvas object nodes.
 * (This is the base class of all other nodes;
 * you can also use this type of node
 * as pure containers to group other nodes.)
 */
class CanvasNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends EventEmitter<EventType> {

    /**
     * Constructor of {@link CanvasNode}.
     */
    constructor(options?: CanvasNodeOptions<EventType>);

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
     * The positioning mode of this node.
     * @default 'relative'
     */
    position: CanvasNodePosition;

    /**
     * Whether the node should be rendered.
     * @default true
     */
    visibility: boolean;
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
    get parentNode(): CanvasNode<CanvasNodeEvent> | null;

    /**
     * An array that contains the child nodes.
     */
    get childNodes(): readonly CanvasNode[];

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
    setListeners(listeners: Partial<Utils.EventListeners<EventType>>): void;

    /**
     * Returns `(node === this) ||
     * (node.parentNode && this.containsChild(node.parentNode))`.
     */
    containsChild(node: CanvasNode): boolean;

    /**
     * Removes a child node.
     */
    removeChild(node: CanvasNode): void;

    /**
     * Append a new child node.
     */
    appendChild(node: CanvasNode): this;

    /**
     * Replace an old child node with a new one.
     */
    replaceChild(oldNode: CanvasNode, newNode: CanvasNode): this;

    /**
     * Insert a new child node before the reference one.
     */
    insertBefore(referenceNode: CanvasNode | null, newNode: CanvasNode): this;

    /**
     * Emit an event on this node
     * and repeat on child nodes.
     */
    broadcast(event: EventType): this;

    /**
     * A hook invoked before any other update.
     * (optional)
     */
    protected beforeUpdate?(): void;

    /**
     * A hook invoked during updating.
     * (optional; typically used to update layout)
     */
    protected updateLayout?(): void;

    /**
     * A hook invoked after update finishes.
     * (optional)
     */
    protected afterUpdate?(): void;

    /**
     * Update this node following the procedures below:
     * 1. Invoke `beforeUpdate` on this node and child nodes;
     * 2. Update layout:
     *     - Compute layout of this node;
     *     - Invoke `updateLayout` on this node;
     *     - repeat on child nodes;
     * 3. Invoke `afterUpdate` on this node and child nodes.
     * (This method is bound to the instance automatically.)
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
     * Render the node and its child nodes.
     * (Invokes {@link renderSelf} internally
     * and is bound to the instance automatically.)
     */
    render(renderer: Renderer): void;

    /**
     * Returns `true` if (x, y) is inside the bounds of this node.
     * (You can override this to achieve more precise detection.)
     */
    containsPoint(x: number, y: number): boolean;
}
```
