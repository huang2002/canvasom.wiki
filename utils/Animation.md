# Animation

```ts
/**
 * Type of animation callback.
 */
type AnimationCallback = (currentValue: number) => void;

/**
 * Type of options of {@link Animation}.
 */
interface AnimationOptions {
    /**
     * Start value.
     */
    from: number;
    /**
     * End value.
     */
    to: number;
    /**
     * Duration of animation. (ms)
     * @default 1000
     */
    duration?: number;
    /**
     * The timing function to use.
     * @default Timing.linear
     */
    timing?: TimingFunction;
    /**
     * The callback function
     * that receives current value
     * and responds to it.
     */
    callback: AnimationCallback;
}

/**
 * Class of animations.
 */
class Animation {

    /**
     * Constructor of {@link Animation}.
     */
    constructor(options: AnimationOptions);

    /**
     * Start value.
     */
    from: number;

    /**
     * End value.
     */
    to: number;

    /**
     * Duration of animation. (ms)
     * @default 1000
     */
    duration: number;

    /**
     * The timing function to use.
     * @default Timing.linear
     */
    timing: TimingFunction;

    /**
     * The callback function
     * that receives current value
     * and responds to it.
     */
    callback: AnimationCallback;

    /**
     * Whether the animation is active.
     */
    get active(): boolean;

    /**
     * Start the animation.
     * (Executes `Schedule.animate(this)` automatically.)
     */
    start(timeStamp: number): void;

    /**
     * Stop the animation.
     * (Executes `Schedule.cancelAnimation(this)` automatically.)
     */
    stop(timeStamp: number): void;

    /**
     * Resume the animation.
     * (Executes `Schedule.animate(this)` automatically.)
     */
    resume(timeStamp: number): void;

    /**
     * Finish the animation.
     * (Executes `Schedule.cancelAnimation(this)` automatically.)
     */
    finish(): void;

    /**
     * Update the animation.
     */
    update(timeStamp: number): void;
}
```
