# FlowNode

```ts
/**
 * Type of flow direction.
 */
type FlowDirection = 'x' | 'y';

/**
 * Type of options of {@link FlowNode}.
 */
type FlowNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * Flow direction.
     * @default 'x'
     */
    direction: FlowDirection;
    /**
     * Gap between child nodes.
     * @default 0
     */
    gap: number;

    /**
     * @override CanvasNodeOptions.penetrable
     * @default true
     */
    penetrable: boolean;
}>);

/**
 * Class of container nodes that make child nodes align like flows.
 */
class FlowNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link FlowNode}.
     */
    constructor(options?: FlowNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     */
    readonly tag: string;

    /**
     * Flow direction.
     * @default 'x'
     */
    direction: FlowDirection;

    /**
     * Gap between child nodes.
     * @default 0
     */
    gap: number;

    /**
     * @override CanvasNode.penetrable
     * @default true
     */
    penetrable: boolean;

    /**
     * @override CanvasNode.updateLayout
     */
    protected updateLayout(timeStamp: number): void;

    /**
     * @override CanvasNode.getRecordOptions
     */
    getRecordOptions(): NodeRecordOptions;
}
```
