# Flow

```ts
type FlowDirection = 'x' | 'y';

type FlowOptions = NodeOptions & Partial<{
    direction: FlowDirection;
}>;

class Flow extends Node {

    static defaults: FlowOptions;

    constructor(options?: Readonly<FlowOptions>);

    readonly tag = "flow";

    /**
     * The direction in which child
     * nodes should be aligned
     */
    direction: FlowDirection;

}
```
