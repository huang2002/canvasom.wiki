# Event

```ts
/**
 * The interface of event options
 * @param T the type of event data
 */
interface EventOptions<T> {

    /**
     * Whether the default action can be canceled
     */
    cancelable?: boolean;

    /**
     * Whether the event bubbles
     */
    bubbles?: boolean;

    /**
     * The event target
     */
    target?: EventTarget | null;

    /**
     * The event data
     */
    data: Readonly<T>;
}

/**
 * The class of events
 */
class Event<T> {

    /**
     * @param type The event type
     * @param options The event options
     */
    constructor(type: string, options?: EventOptions<T>);

    /**
     * The event type
     */
    readonly type: string;

    /**
     * Whether the default action can be canceled
     */
    readonly cancelable: boolean;

    /**
     * Whether the event bubbles
     */
    readonly bubbles: boolean;

    /**
     * The event target
     */
    readonly target: EventTarget | null;

    /**
     * The event data
     */
    readonly data: Readonly<T>;

    /**
     * Whether `preventDefault` has been invoked
     */
    readonly defaultPrevented: boolean;

    /**
     * Whether `stopPropagation` has been invoked
     */
    readonly propagationStopped: boolean;

    /**
     * Prevent the default action
     */
    preventDefault(): void;

    /**
     * Stop the propagation of the event
     */
    stopPropagation(): void;

}
```
