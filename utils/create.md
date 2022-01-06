# create

```ts
/**
 * Type of node constructors.
 */
type NodeConstructor<OptionType = any> = new (options?: OptionType) => CanvasNode;

/**
 * Extract type of parameters of the given node constructor.
 */
type NodeConstructorParameters<Constructor extends NodeConstructor> = Constructor extends NodeConstructor<infer T> ? T : never;

/**
 * Create a node from the given arguments.
 */
const create: <ConstructorType extends NodeConstructor<any> = NodeConstructor<any>>(constructor: ConstructorType, options?: NodeConstructorParameters<ConstructorType> | null | undefined, childNodes?: CanvasNode<CanvasNodeEvents>[] | undefined) => InstanceType<ConstructorType>;
```
