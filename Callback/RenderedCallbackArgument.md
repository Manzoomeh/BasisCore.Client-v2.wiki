class that use in send data to `OnRendered` callback in BasisCore component. this class inherit from [CallbackArgument][0].

```typescript
export declare type RenderedCallbackArgument = CallbackArgument & {
  source?: ISource;
  result?: any;
};
```

## properties:

- **_source_**  
   [ISource][1] object that use in processing.

- **_result_**  
   This property represent result of processing command component.

[0]: CallbackArgument
[1]: ISource
