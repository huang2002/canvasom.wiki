# State

```ts
/**
 * Type of state-related event data.
 */
interface StateEventData<DataType> {
    readonly previousValue: DataType;
    readonly currentValue: DataType;
}

/**
 * Emits when state will change.
 * (You can cancel this event to prevent state from changing.)
 */
type StateBeforeChangeEvent<DataType> = Event<'beforeChange', StateEventData<DataType>>;

/**
 * Emits when state has changed.
 */
type StateAfterChangeEvent<DataType> = Event<'afterChange', StateEventData<DataType>>;

/**
 * Type of state events.
 */
type StateEvent<DataType> = (StateBeforeChangeEvent<DataType> | StateAfterChangeEvent<DataType>);

/**
 * Class of state objects.
 */
class State<DataType = unknown> extends EventEmitter<StateEvent<DataType>> {

    /**
     * Constructor of {@link State}.
     */
    constructor(initialValue: DataType);

    /**
     * Get the current value.
     */
    get value(): DataType;

    /**
     * Set the current value.
     * (Emits `beforeChange` and `afterChange` events.)
     */
    set value(newValue: DataType);
}
```
