# Group

```ts
/**
 * A utility node type that can be
 * used to group a set of nodes
 */class Group extends Node {

    readonly tag = "group";
    protected _flexible: boolean;

    containsPoint(x: number, y: number): boolean;

    protected _render(context: CanvasRenderingContext2D): void;
}
```
