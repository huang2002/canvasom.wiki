# Schedule

```ts
/**
 * The namespace for schedule-related APIs
 */
namespace Schedule {

    /**
     * Mark a node as expired (usually used internally)
     */
    function mark(node: Node): void;

    /**
     * Unmark an node and its child nodes
     * (you can use this to cancel the updating of
     * a node and its child nodes for some purpose)
     */
    function unmark(node: Node): void;

    /**
     * Get a promise that resolves when next tick is about to end
     * (after all updates are finished)
     */
    function nextTick(): Promise<void>;

}
```
