# AlignNode

```ts
/**
 * Type of align parameter.
 */
type AlignMode = 'begin' | 'center' | 'end';

/**
 * Type of options of {@link AlignNode}.
 */
type AlignNodeOptions<EventType extends CanvasNodeEvent> = (CanvasNodeOptions<EventType> & Partial<{
    /**
     * Horizontal align.
     * @default 'begin'
     */
    alignX: AlignMode;
    /**
     * Vertical align.
     * @default 'begin'
     */
    alignY: AlignMode;
}>);

/**
 * Class of container nodes that align child nodes.
 */
class AlignNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends CanvasNode<EventType> {

    /**
     * Constructor of {@link AlignNode}.
     */
    constructor(options?: AlignNodeOptions<EventType>);

    /**
     * Horizontal align.
     * @default 'begin'
     */
    alignX: AlignMode;

    /**
     * Vertical align.
     * @default 'begin'
     */
    alignY: AlignMode;

    /**
     * @override CanvasNode.penetrable
     * @default true
     */
    penetrable: boolean;

    /**
     * @override CanvasNode.updateLayout
     */
    protected updateLayout(): void;
}
```
