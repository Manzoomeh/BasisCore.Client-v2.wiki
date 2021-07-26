Type that use in send data to `OnProcessing` and `OnProcessed` callback in all BasisCore [HTML Components][1]. this class inherit from [CallbackArgument][0].

```typescript
export declare type HtmlCallbackArgument = CallbackArgument & {
  id: string;
  value: any;
};
```

## properties:

- **_id_**  
   Name of source that must be add.
- **_value_**  
   Value that must be add as source.

[0]: CallbackArgument
[1]: APIComponent
