# CanvasRoot

```ts
/**
 * The type of pointer.
 */
type PointerType = 'mouse' | 'touch';

/**
 * Type of options of {@link CanvasRoot}.
 */
type CanvasRootOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * Renderer instance to use.
     * (If this is omitted, one will be created internally.)
     */
    renderer: Renderer;
    /**
     * Whether to always clear the canvas before rendering.
     * (The canvas will be automatically cleared
     * if `this.style.fillStyle === null`.)
     * @default false
     */
    forceClear: boolean;
    /**
     * The type of the pointer.
     * @default Utils.Constants.SUPPORTS_TOUCH_EVENTS ? 'touch' : 'mouse'
     */
    pointerType: PointerType;
    /**
     * Ignore pointer move events
     * that are not started on the canvas.
     * @default true
     */
    ignoreHover: boolean;
}>);

/**
 * Class of canvas-object-model roots.
 */
class CanvasRoot<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * The id used for mouses.
     */
    static mouseId: number;

    /**
     * Constructor of {@link CanvasRoot}.
     */
    constructor(options?: CanvasRootOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

    /**
     * The renderer instance in use.
     */
    renderer: Renderer;

    /**
     * Whether to always clear the canvas before rendering.
     * (The canvas will be automatically cleared
     * if `this.style.fillStyle === null`.)
     * @default false
     */
    forceClear: boolean;

    /**
     * Ignore pointer move events
     * that are not started on the canvas.
     * @default true
     */
    ignoreHover: boolean;

    /**
     * The type of the pointer.
     * @default Utils.Constants.SUPPORTS_TOUCH_EVENTS ? 'touch' : 'mouse'
     */
    readonly pointerType: PointerType;

    /**
     * pointerId -> startEvent
     */
    readonly pointerStart: Map<number, CanvasPointerEvent | null>;

    /**
     * Returns `this.renderer.width`.
     */
    get width(): number;

    /**
     * Returns `this.renderer.height`.
     */
    get height(): number;

    /**
     * @override CanvasNode.beforeUpdate
     */
    protected beforeUpdate(timeStamp: number): void;

    /**
     * @override CanvasNode.renderSelf
     */
    protected renderSelf(renderer: Renderer): void;

    /**
     * Render the child nodes using `this.renderer`.
     * @override CanvasNode.renderSync
     */
    renderSync(): void;

    /**
     * Render this node asynchronously.
     * (equal to `Schedule.render(thisNode)`)
     */
    render(): void;

    /**
     * Invokes `this.updateSync` & `this.renderSync`.
     */
    updateAndRenderSync(timeStamp: number): void;

    /**
     * Invokes `this.update` & `this.render`.
     */
    updateAndRender(): void;

    /**
     * Attach event listeners to the canvas.
     * (invoked automatically during instance creation)
     */
    attachListeners(): void;

    /**
     * Detach event listeners to the canvas.
     */
    detachListeners(): void;

    /**
     * @override CanvasNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
