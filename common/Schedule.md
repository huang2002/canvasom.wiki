# Schedule

```ts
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
     * Register a callback that will be invoked when
     * next tick is about to end; or, get a promise
     * that will be resolved at that time
     * (after all updates are finished)
     */
    function nextTick(callback: () => void): void;
    function nextTick(): Promise<void>;

    /**
     * Register an animation
     * (animations are automatically registered in `animation.start`)
     */
    function registerAnimation(animation: Animation<any>): void;

    /**
     * Remove an animation
     * (animations are automatically removed when stopped)
     */
    function removeAnimation(animation: Animation<any>): void;

}
```
