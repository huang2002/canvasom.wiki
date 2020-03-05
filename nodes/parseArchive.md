# parseArchive

```ts
interface NodeArchive {
    tag: string;
    options?: object;
    childNodes?: NodeArchive[];
}

/**
 * Parse the node archive and get the node
 */const parseArchive: (archive: NodeArchive) => Node;
```
