# Schedule

```ts
type ScheduleCallback = () => void;
namespace Schedule {

    /**
     * Mark a node as expired (usually used internally)
     */
    const mark: (node: Node) => void;
    /**
     * Unmark an node and its child nodes
     * (you can use this to cancel the updating of
     * a node and its child nodes for some purpose)
     */
    const unmark: (node: Node) => void;

    type NextTick = ((callback: ScheduleCallback) => void) | (() => Promise<void>);

    /**
     * Register a callback that will be invoked when
     * next tick is about to end; or, get a promise
     * that will be resolved at that time
     * (after all updates are finished)
     */
    const nextTick: NextTick;

    /**
     * Register an animation
     * (animations are automatically registered in `animation.start`)
     */
    const registerAnimation: (animation: Animation<any>) => void;

    /**
     * Remove an animation
     * (animations are automatically removed when stopped)
     */
    const removeAnimation: (animation: Animation<any>) => void;
}
```
