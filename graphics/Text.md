# Text

```ts
interface TextOptions extends NodeOptions {
    data: string;
}

class Text extends Node {

    static defaults: Partial<TextOptions>;

    constructor(options: Readonly<TextOptions>);

    readonly tag = "text";

    /**
     * The text content
     */
    data: string;

}
```
