# parseArchive

```ts
interface NodeArchive {
    tag: string;
    options?: object;
    childNodes?: NodeArchive[];
}

/**
 * Parse the node archive and get the node
 */
function parseArchive(archive: NodeArchive): Node;
```
