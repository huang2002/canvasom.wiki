# createFromRecord

```ts
/**
 * Acceptable value type in node records.
 */
type NodeRecordValue = string | number | boolean | null | NodeRecordValue[] | {
    [key: string]: NodeRecordValue;
};

/**
 * Type of options in node record.
 */
type NodeRecordOptions = Record<string, NodeRecordValue>;

/**
 * Type of node records.
 */
interface NodeRecord {
    tag: string;
    options: NodeRecordOptions;
    childNodes?: NodeRecord[];
}

/**
 * Create a node from record.
 */
const createFromRecord: (record: NodeRecord) => CanvasNode<any>;
```
