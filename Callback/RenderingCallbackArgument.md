class that use in send data to `OnRendering` callback in BasisCore component. this class inherit from [CallbackArgument][0].

```typescript
export declare type RenderingCallbackArgument = CallbackArgument & {
  prevent: boolean;
  source?: ISource;
};
```

## properties:

- **_prevent_**  
   Boolean property that can use by callback to prevent processing command component. default value is `false`.
- **_source_**  
   [ISource][1] object that use in processing.

[0]: CallbackArgument
[1]: ISource
