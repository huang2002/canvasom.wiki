# Draggable

```ts
/**
 * Emits on Draggable instances when dragging states change
 * (event type: 'dragStart' | 'drag' | 'dragEnd';
 * the data equal those of original pointer events;
 * 'dragStart' and 'drag' events are cancelable)
 */type DragEvent = Event<PointerEventData>;
type DraggableOptions = EventTargetOptions & Partial<{
    active: boolean;
    target: Node | null;
    control: Node | null;
}>;
class Draggable extends EventTarget implements Required<DraggableOptions> {

    static defaults: DraggableOptions;

    constructor(options?: Readonly<DraggableOptions>);

    /**
     * The control node to which pointer event listeners are attached
     * @default target
     */
    readonly control: Node | null;

    /**
     * The target node to which dragging applies
     * @default null
     */
    target: Node | null;

    /**
     * Whether dragging is currently allowed
     * @default true
     */
    active: boolean;

    /**
     * Whether dragging is happening
     */
    isDragging: boolean;

    /**
     * The offset of the dragging point
     * from the control node
     */
    offsetX: number;
    offsetY: number;

    /**
     * Internal listeners
     */
    onPointerDown(event: PointerEvent): void;
    onPointerMove(event: PointerEvent): void;
    onPointerUp(event: PointerEvent): void;

    /**
     * Set the dragging control
     */
    setControl(control: Node | null): void;
}
```
