# Timing

```ts
type TimingFunction = (x: number) => number;

/**
 * The namespace of built-in timing functions
 * and timing function factories
 */namespace Timing {

    const linear: TimingFunction;

    const cubic: {
        (x1: number, y1: number, x2: number, y2: number): TimingFunction;
        accuracy: number;
    };

    const ease: TimingFunction;
    const easeIn: TimingFunction;
    const easeOut: TimingFunction;
    const easeInOut: TimingFunction;

    const steps: (stepCount: number, start?: boolean | undefined) => TimingFunction;
}
```
