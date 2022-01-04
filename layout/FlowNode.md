# FlowNode

```ts
/**
 * Type of flow direction.
 */
type FlowDirection = 'x' | 'y';

/**
 * Type of options of {@link FlowNode}.
 */
type FlowNodeOptions<EventType extends CanvasNodeEvent> = (CanvasNodeOptions<EventType> & Partial<{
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
}>);

/**
 * Class of container nodes that make child nodes align like flows.
 */
class FlowNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends CanvasNode<EventType> {

    /**
     * Constructor of {@link FlowNode}.
     */
    constructor(options?: FlowNodeOptions<EventType>);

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
    protected updateLayout(): void;
}
```
