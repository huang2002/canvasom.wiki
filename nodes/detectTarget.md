# detectTarget

```ts
/**
 * Find out which node is the target of the point at the given position
 * (using `node.containsPoint` internally)
 * @param interactive Whether to check `node.interactive`
 * @returns The last node that contains the point
 * if there is one; null otherwise
 */const detectTarget: (nodes: Node[], x: number, y: number, interactive?: boolean | undefined) => Node | null;
```
