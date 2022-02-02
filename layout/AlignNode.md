# AlignNode

```ts
/**
 * Type of align parameter.
 */
type AlignMode = 'begin' | 'center' | 'end';

/**
 * Type of options of {@link AlignNode}.
 */
type AlignNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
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
     * @override CanvasNodeOptions.penetrable
     * @default true
     */
    penetrable: boolean;
}>);

/**
 * Class of container nodes that align child nodes.
 */
class AlignNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link AlignNode}.
     */
    constructor(options?: AlignNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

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
    protected updateLayout(timeStamp: number): void;
}
```
