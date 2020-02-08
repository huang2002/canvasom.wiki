# EventTarget

```ts
/**
 * The type of event listeners
 */
type Listener = (event: Event<any>) => void;

/**
 * The class of event targets
 */
class EventTarget {

    /**
     * The parent target
     * (if an event bubbles, it will spread to the parent)
     */
    protected _parent: EventTarget | null;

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
     * Dispatch a event
     * @returns event.defaultPrevented
     */
    dispatchEvent(event: Event<unknown>): boolean;

}
```
