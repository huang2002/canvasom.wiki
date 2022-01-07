# Schedule

```ts
namespace Schedule {

    /**
     * Add the given node to update list.
     * (The node will be updated asynchronously.)
     */
    const update: (node: CanvasNode<any>) => void;

    /**
     * Remove the given node from update list.
     */
    const cancelUpdate: (node: CanvasNode<any>) => void;

    /**
     * Add the given root to render list.
     * (The root will be rendered asynchronously.)
     */
    const render: (root: CanvasRoot<any>) => void;

    /**
     * Remove the given root from render list.
     */
    const cancelRender: (root: CanvasRoot<any>) => void;

    /**
     * Add the given root to both update list and render list.
     * (The root will be rendered asynchronously.)
     */
    const updateAndRender: (root: CanvasRoot<any>) => void;

    /**
     * Remove the given root from both update list and render list.
     */
    const cancelUpdateAndRender: (root: CanvasRoot<any>) => void;
}
```
