# TextNode

```ts
/**
 * Type of options of {@link TextNode}.
 */
type TextNodeOptions<EventType extends CanvasNodeEvent> = (CanvasNodeOptions<EventType> & Partial<{
    /**
     * The text content.
     * @default ''
     */
    content: string;
}>);

/**
 * Class of text nodes.
 */
class TextNode<EventType extends CanvasNodeEvent = CanvasNodeEvent> extends CanvasNode<EventType> {

    /**
     * Constructor of {@link TextNode}.
     */
    constructor(options?: TextNodeOptions<EventType>);

    /**
     * The text content.
     * @default ''
     */
    content: string;

    /**
     * @override CanvasNode.renderSelf
     */
    protected renderSelf(renderer: Renderer): void;
}
```
