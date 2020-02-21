# Center

```ts
type CenterDirection = 'x' | 'y' | 'both';

type CenterOptions = NodeOptions & Partial<{
    direction: CenterDirection;
    width: number;
    height: number;
}>;

/**
 * A type of container that centers its child nodes
 */
class Center extends Node {

    static defaults: CenterOptions;

    constructor(options?: Readonly<CenterOptions>);

    readonly tag = "center";

    /**
     * The direction in which the child nodes
     * should be centered
     */
    direction: CenterDirection;

    /**
     * The container size
     */
    width: number;
    height: number;

}
```
