# Event

```ts
interface EventOptions<T> {
    cancelable?: boolean;
    bubbles?: boolean;
    target?: EventTarget | null;
    data: Readonly<T>;
}
class Event<T> {

    constructor(type: string, options?: EventOptions<T>);

    readonly type: string;

    /**
     * Whether the default action can be canceled
     * @default false
     */
    readonly cancelable: boolean;

    /**
     * Whether the event bubbles
     * @default false
     */
    readonly bubbles: boolean;

    readonly target: EventTarget | null;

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
