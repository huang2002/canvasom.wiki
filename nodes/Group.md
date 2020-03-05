# Group

```ts
/**
 * A utility node type that can be
 * used to group a set of nodes
 */class Group extends Node {

    readonly tag = "group";
    penetrable: boolean;
    protected _flexible: boolean;

    protected _render(context: CanvasRenderingContext2D): void;
}
```
