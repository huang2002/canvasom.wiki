# Utils

```ts
namespace Utils {

    namespace Const {

        /**
         * Math.PI * 2
         */
        const TWO_PI: number;

        /**
         * Math.PI / 2
         */
        const HALF_PI: number;

        /**
         * Math.PI * 1.5
         */
        const THREE_HALVES_PI: number;

        /**
         * 'rgba(0,0,0,0)'
         */
        const TRANSPARENT: string;

        /**
         * Whether it is now in touch mode
         * (detected using `navigator.maxTouchPoints`
         * and `navigator.userAgent`)
         */
        const IS_TOUCH_MODE: boolean;

    }

    /**
     * Remove the element at the given index in the array
     */
    function removeIndex(array: unknown[], index: number): void;

    /**
     * Insert the item at the given index in the array
     */
    function insertIndex<T = unknown>(array: T[], index: number, item: T): void;

    /**
     * @returns typeof value === 'undefined' ? defaultValue : value
     */
    function pick<T>(value?: T, defaultValue: T): T;

    /**
     * @returns rad / Math.PI * 180
     */
    function rad2deg(rad: number): number;

    /**
     * @returns deg / 180 * Math * PI
     */
    function deg2rad(deg: number): number;

    /**
     * @returns value < min ? min : (value > max ? max : value)
     * @example
     * ```js
     * COM.Utils.clamp(6, 0, 10); // 6
     * COM.Utils.clamp(-6, 0, 10); // 0
     * COM.Utils.clamp(66, 0, 10); // 10
     * ```
     */
    function clamp(value: number, min: number, max: number): number;

    /**
     * @returns a + (b - a) * k
     */
    function mix: (a: number, b: number, k: number): number;

    /**
     * Get all the roots of the given node
     */
    function getRoots(node: Node): Root[];

    /**
     * Render the nodes with the given context
     */
    function renderNodes(nodes: Node[], context: CanvasRenderingContext2D): void;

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
     * // 1s later in console: 2
     * ```
     */
    function debounce<T extends unknown[]>(
        fn: (...args: T) => any,
        delay: number,
        thisArg?: unknown
    ): (...args: T) => void;

}
```
