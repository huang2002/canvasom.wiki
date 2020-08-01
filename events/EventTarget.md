# EventTarget

```ts
type Listener = (event: Event<any>) => void;
interface ListenerRecord {
    listener: Listener;
    once: boolean;
}
interface ListenerDeclaration {
    [type: string]: Listener | {
        listener: Listener;
        once: boolean;
    };
}
type EventTargetOptions = Partial<{
    listeners: ListenerDeclaration;
}>;
class EventTarget {

    /**
     * The parent target
     * (if an event bubbles, it will spread to the parent)
     */
    protected _parent: EventTarget | null;

    /**
     * A utility setter that enables you to
     * set several listeners at one time
     * @example
     * ```js
     * eventTarget.listeners = {
     *     pointerup: (event) => {
     *         // ...
     *     },
     *     pointermove: {
     *         listener: (event) => {
     *             // ...
     *         },
     *         once: true
     *     }
     * };
     * ```
     */
    set listeners(listeners: ListenerDeclaration);

    /**
     * Add a listener the given type of event
     * @param once Whether the listener should be
     * removed once it is invoked (default: false)
     */
    addListener(type: string, listener: Listener, once?: boolean): this;

    /**
     * Remove a listener
     * (the same arguments as those passed to `addListener`
     * should be provided; regards once as false when it is omitted)
     */
    removeListener(type: string, listener: Listener, once?: boolean): this;

    /**
     * @returns event.defaultPrevented
     */
    dispatchEvent(event: Event<unknown>): boolean;
}
```
