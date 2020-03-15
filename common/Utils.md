# Utils

```ts
namespace Utils {

    const Const: {
        /**
         * Math.PI * 2
         */
        readonly TWO_PI: number;
        /**
         * Math.PI / 2
         */
        readonly HALF_PI: number;
        /**
         * Math.PI * 1.5
         */
        readonly THREE_HALVES_PI: number;
        /**
         * 'rgba(0,0,0,0)'
         */
        readonly TRANSPARENT: "rgba(0,0,0,0)";
        /**
         * Whether it is now in touch mode
         * (detected using `navigator.maxTouchPoints`
         * and `navigator.userAgent`)
         */
        readonly IS_TOUCH_MODE: boolean;
    };

    /**
     * Remove the element at the given index in the array
     */
    const removeIndex: (array: unknown[], index: number) => void;

    /**
     * Insert the item at the given index in the array
     */
    const insertIndex: <T = unknown>(array: T[], index: number, item: T) => void;

    /**
     * @returns typeof value === 'undefined' ? defaultValue : value
     */
    const pick: <T>(value: T | undefined, defaultValue: T) => T;

    /**
     * @returns rad / Math.PI * 180
     */
    const rad2deg: (rad: number) => number;

    /**
     * @returns deg / 180 * Math * PI
     */
    const deg2rad: (deg: number) => number;

    /**
     * @returns a + (b - a) * k
     */
    const mix: (a: number, b: number, k: number) => number;

    /**
     * @returns value < min ? min : (value > max ? max : value)
     * @example
     * ```js
     * COM.Utils.clamp(6, 0, 10);
     * COM.Utils.clamp(-6, 0, 10);
     * COM.Utils.clamp(66, 0, 10);
     * ```
     */
    const clamp: (value: number, min: number, max: number) => number;

    /**
     * Get the path from the given node to its root
     */
    const getPath: (node: Node) => Node[];

    /**
     * Render the nodes with the given context
     */
    const renderNodes: (nodes: Node[], context: CanvasRenderingContext2D) => void;

    /**
     * Get a wrapper of the function that invokes it
     * after the given delay when called. When
     * several calls are made before the function is
     * actually invoked, only the last one will take
     * effect and the timer will be reset.
     * @example
     * ```js
     * const f = COM.Utils.debounce(console.log, 1000);
     *
     * f(0);
     * f(1);
     * f(2);
     *
     *
     * ```
     */
    const debounce: <T extends unknown[]>(fn: (...args: T) => any, delay: number, thisArg?: unknown) => (...args: T) => void;
    /**
     * Render the bounds of the nodes
     */
    const renderBounds: (nodes: Node[], context: CanvasRenderingContext2D, style?: Partial<CanvasStyle> | undefined) => void;
}
```
