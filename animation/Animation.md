# Animation

```ts
interface AnimationUpdateEventData<T extends Node> {
    target: T;
    offset: number;
    states: Partial<Record<keyof T, number>>;
}

/**
 * Emits on updating animations (event type: 'update')
 */type AnimationUpdateEvent<T extends Node> = Event<AnimationUpdateEventData<T>>;
interface AnimationStopEventData {
    finished: boolean;
}

/**
 * Emits on animation stopping (event type: 'stop')
 */type AnimationStopEvent = Event<AnimationStopEventData>;
interface AnimationState {
    offset: number;
    value: number;
}
type AnimationStates<T> = {
    [K in keyof T]?: AnimationState[];
};
interface AnimationFrame<T> {
    offset: number;
    states: Partial<T>;
}
type AnimationOptions<T extends Node, U = T> = EventTargetOptions & Partial<{
    target: T | null;
    states: AnimationStates<U>;
    frames: AnimationFrame<U>[];
    duration: number;
    delay: number;
    timing: TimingFunction;
}>;
class Animation<T extends Node> extends EventTarget implements Required<AnimationOptions<T>> {

    static defaults: AnimationOptions<Node>;

    constructor(options?: Readonly<AnimationOptions<T>>);

    /**
     * Whether the animation is active
     */
    readonly active: boolean;

    /**
     * Last time the animation starts
     */
    readonly startTime: number;

    /**
     * The offset time (now - startTime - delay - pauseTime)
     */
    readonly offsetTime: number;

    /**
     * The animation target
     * (the animation won't work without a target)
     * @default null
     */
    target: T | null;

    /**
     * @default 1000
     */
    duration: number;

    /**
     * @default 0
     */
    delay: number;

    /**
     * @default Timing.linear
     */
    timing: TimingFunction;

    /**
     * Computed state map
     */
    set states(states: AnimationStates<T>);
    get states(): AnimationStates<T>;

    /**
     * A utility setter that enables you to
     * declare animation states in frame order
     * @example
     * ```js
     * animation.frames = [{
     *     offset: .5,
     *     states: {
     *         // ...
     *     }
     * }, {
     *     offset: 1,
     *     states: {
     *         // ...
     *     }
     * }];
     * ```
     */
    set frames(frames: AnimationFrame<T>[]);

    /**
     * Animation controling methods
     */
    start(): void;
    stop(): void;
    pause(): void;
    finish(): void;
    cancel(): void;

    /**
     * Update the animation
     * (usually used internally)
     */
    update(): void;
}
```
