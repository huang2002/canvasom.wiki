# Sizing

```ts
type SizingResult = Readonly<{
    width: number;
    height: number;
    styleWidth: number;
    styleHeight: number;
    left: number;
    top: number;
    scale: number;
}>;
type SizingStrategy = (designWidth: number, designHeight: number, refWidth: number, refHeight: number, margin: number) => SizingResult;

/**
 * This namespace contains the built-in sizing strategies
 * (you can create your own one if needed; when doing so,
 * you can refer to the source code of these built-in ones)
 */namespace Sizing {
    /**
     * Fill all available space in container
     */
    const Fill: SizingStrategy;
    /**
     * Scale the canvas to the maximum size
     * that the container can contain
     */
    const Contain: SizingStrategy;
    /**
     * Just center the canvas without scaling
     * (ignores the margin parameter)
     */
    const None: SizingStrategy;
    /**
     * Scale the canvas but keep the width fixed
     * and stretch the height to the maximum
     */
    const FixedWidth: SizingStrategy;
    /**
     * Scale the canvas but keep the height fixed
     * and stretch the width to the maximum
     */
    const FixedHeight: SizingStrategy;
    /**
     * A smart fixed strategy that adopts `FixedWidth` when
     * the ratio(width / height) of container is larger than
     * that of the design size; or `FixedHeight` otherwise
     */
    const Fixed: SizingStrategy;
}
```
