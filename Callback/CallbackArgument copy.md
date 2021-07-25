Base class for all object that send to callback method from rendering context. this callback define by user for BasisCore command component for manage rendering process notify of some event happen.

## CallbackArgument

Base class for all object that send to callback method from rendering context.

```typescript
export declare type CallbackArgument = {
  context: IContext;
  node: Node;
};
```

### properties:

- **_context_**  
   Determine rendering context. for more information, visit [IContext][0]

```typescript
export declare type CallbackArgument = {
  context: IContext;
  node: Node;
};

export declare type RenderingCallbackArgument = CallbackArgument & {
  prevent: boolean;
  source?: ISource;
};

export declare type RenderedCallbackArgument = CallbackArgument & {
  source?: ISource;
  result?: any;
};

export declare type APIProcessingCallbackArgument = CallbackArgument & {
  request: Request;
  response: Promise<Response> | Response;
};

export declare type APIProcessedCallbackArgument = CallbackArgument & {
  request: Request;
  response: Response;
  results: Data[];
};

export declare type HtmlCallbackArgument = CallbackArgument & {
  id: string;
  value: any;
};

export declare type SourceCallbackArgument = CallbackArgument & {
  source?: ISource;
};
```

[0]: IContext
