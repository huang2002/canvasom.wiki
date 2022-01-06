# TextNode

```ts
/**
 * Type of options of {@link TextNode}.
 */
type TextNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * The text content.
     * @default ''
     */
    content: string;
}>);

/**
 * Class of text nodes.
 */
class TextNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link TextNode}.
     */
    constructor(options?: TextNodeOptions<Events>);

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
