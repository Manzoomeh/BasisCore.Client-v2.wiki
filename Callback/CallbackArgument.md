Base class for all object that send to callback method from rendering context. this callback define by user for BasisCore command component for manage rendering process notify of some event happen.

```typescript
export declare type CallbackArgument = {
  context: IContext;
  node: Node;
};
```

## properties:

- **_context_**  
   Determine rendering context. for more information, visit [IContext][0]
- **_node_**  
   Component related Html [Node][1].

[0]: IContext
[1]: https://developer.mozilla.org/en-US/docs/Web/API/Node
