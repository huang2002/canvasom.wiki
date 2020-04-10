# create

```ts
type NodeConstructor<T extends Node, U> = new (options: U) => T;

/**
 * The node registry that maps node tags to their constructors
 * Initial map:
 * - 'arc' -> Arc
 * - 'line' -> Line
 * - 'rect' -> Rect
 * - 'sector' -> Sector
 * - 'text' -> Text
 * - 'image' -> Image
 * - 'root' -> Root
 * - 'group' -> Group
 * - 'scroll' -> Scroll
 * - 'align' -> Align
 * - 'flow' -> Flow
 * - 'grid' -> Grid
 */const registry: Map<string, NodeConstructor<any, any>>;

/**
 * Create a node of the given type
 * @example
 * ```js
 * const root = COM.create('root', {
 *     width: 480,
 *     height: 320
 * }, [
 *     COM.create('text', {
 *         data: 'hello, world!',
 *         style: {
 *             fillStyle: '#000'
 *         }
 *     })
 * ]);
 * ```
 */const create: <T extends Node, U>(type: string | NodeConstructor<T, U>, options: U, childNodes?: Node[] | undefined) => T;
```
