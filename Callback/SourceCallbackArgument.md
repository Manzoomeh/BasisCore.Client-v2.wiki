Type that use in send data to `OnProcessing` callback in all BasisCore [SourceBase Components][1] and callback method in [Callback Component][2]. this class inherit from [CallbackArgument][0].

```typescript
export declare type SourceCallbackArgument = CallbackArgument & {
  source?: ISource;
};
```

## properties:

- **_source_**  
   [ISource][3] object present a data that using in execution process of component.

[0]: CallbackArgument
[1]: SourceBaseComponent
[2]: CallbackComponent
[3]: ISource
