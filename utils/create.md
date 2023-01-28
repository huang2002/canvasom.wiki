# create

```ts
/**
 * Create a node from the given arguments.
 */
const create: <ConstructorType extends NodeConstructor<any> = NodeConstructor<any>>(constructor: ConstructorType, options?: NodeConstructorParameters<ConstructorType> | null | undefined, childNodes?: CanvasNode<any>[]) => InstanceType<ConstructorType>;
```
