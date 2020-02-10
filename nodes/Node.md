# Node

```ts
interface ListenerDeclaration {
    [type: string]: Listener | {
        listener: Listener;
        once: boolean;
    };
}

type NodeOptions = Partial<{
    id: string;
    classNames: string[];
    visible: boolean;
    interactive: boolean;
    penetrable: boolean;
    x: number;
    y: number;
    style: Partial<CanvasStyle>;
    listeners: ListenerDeclaration;
}>;

/**
 * The base class of nodes that is extended and implemented
 * by many other classes to provide various node types
 * (you can also extend and implement yours if really needed)
 */
abstract class Node extends EventTarget {

    static defaults: NodeOptions;

    constructor(options?: Readonly<NodeOptions>);

    /**
     * The tag name of the node
     * (all extended node types should specify their own
     * unique tags and the tag should be used as the key
     * to store theirs constructors in node the registry)
     */
    abstract readonly tag: string;

    /**
     * The id of the node, which should be unique
     */
    readonly id: string;

    /**
     * The class name list of the node
     */
    readonly classNames: string[];

    /**
     * The child nodes of the node
     */
    readonly childNodes: readonly Node[];

    /**
     * The computed bounds of the node
     * (can be adjusted internally)
     */
    readonly bounds: Bounds;

    /**
     * The computed left/top position of the node
     * (differs from `bounds.left/top`; These two
     * properties are computed automatically and
     * used as the initial left/top of the bounds;
     * use these two as the reference point of your
     * rendering instead of `bounds.left/top`)
     */
    readonly left: number;
    readonly top: number;

    /**
     * The computed style properties
     * (use this in your rendering instead of using `style`)
     */
    readonly computedStyle: Readonly<CanvasStyle>;

    /**
     * Whether the node is visible
     * (If this is set to true, rendering will be skipped)
     * @default true
     */
    visible: boolean;

    /**
     * Whether the node is interactive
     * (If this is set to false, not only this node but also
     * its child nodes won't receive interactive events)
     * @default false
     */
    interactive: boolean;

    /**
     * If this is set to true, interactive detection will
     * skip this node and detect its child nodes directly
     * @default false
     */
    penetrable: boolean;

    /**
     * The offset of the node
     * (this will affect the positions of child nodes)
     */
    x: number;
    y: number;

    /**
     * The style of the node
     * (you should update this using either `updateStyle`
     * or `update`; or, the updating may have no effect)
     */
    style: Partial<CanvasStyle>;

    /**
     * The parent node of this node
     */
    readonly parentNode: Node | null;

    /**
     * A utility setter that lets you set several
     * listeners at one time
     * @example
     * ```js
     * node.listeners = {
     *     pointerup: (event) => {
     *         // ...
     *     },
     *     pointermove: {
     *         listener: (event) => {
     *             // ...
     *         },
     *         once: true
     *     }
     * };
     * ```
     */
    set listeners(listeners: ListenerDeclaration);

    /**
     * Tells whether the given node is a child of
     * this node or equals this node
     */
    contains(node: Node): boolean;

    /**
     * Child node manipulating methods
     */
    appendChild<T extends Node>(child: T): T;
    removeChild<T extends Node>(child: T): T;
    replaceChild<T extends Node>(newChild: T, oldChild: Node): T;
    insertBefore<T extends Node>(newChild: T, refChild: Node | null): T;

    /**
     * Select the node(s) with given id/class/tag
     */
    selectId(id: string): Node | null;
    selectClass(className: string): Node[];
    selectTag(tag: string): Node[];

    /**
     * A computing hook
     * (By default, the `compute` methods of child nodes
     * are invoked in this hook; you can override this
     * with your own implemention if needed)
     */
    protected _compute(): void;

    /**
     * Used internally to compute node states
     * (you can invoke this to compute node states
     * synchronously if needed; an example is given below)
     * @example
     * ```js
     * // use `update/updateStyle` instead unless you have to
     *
     * setPropertiesDirectly(node); // set some properties directly
     * node.compute(); // compute the states synchronously
     * COM.Schedule.unmark(node); // unmark the node to avoid extra compution
     * ```
     */
    compute(): void;

    /**
     * Tells whether the node contains the point at the given position
     * (this is optionally implemented by extended classes;
     * if a node doesn't implement this and its `penetrable`
     * property is false, interactive detection will skip
     * both the node and its child nodes)
     */
    containsPoint?(x: number, y: number): boolean;

    /**
     * A rendering hook that extended classes must implement
     * (when implementing your own node type, remember that
     * `this.left/top` is the right start point; you can refer
     * to built-in sub-classes in the source code for examples)
     */
    protected abstract _render(context: CanvasRenderingContext2D): void;

    /**
     * Render the node using the given canvas 2D context
     */
    render(context: CanvasRenderingContext2D): void;

    /**
     * Update the node by giving changed properties
     * (node states will be computed and related roots will be
     * composed, both automatically and asynchronously; you can
     * use `Schedule.nextTick` to wait until the compution is
     * finished to get updated states)
     */
    update(properties: Partial<ThisType<this>>): this;

    /**
     * Similar to update, but updates the style properties
     * (you can also use `update` to update style properties)
     */
    updateStyle(properties: Partial<CanvasStyle>): this;

}
```
