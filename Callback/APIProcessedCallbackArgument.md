class that use in send data to `OnProcessed` callback in BasisCore [API Component][3]. this class inherit from [CallbackArgument][0].

```typescript
export declare type APIProcessedCallbackArgument = CallbackArgument & {
  request: Request;
  response: Response;
  results: Data[];
};
```

## properties:

- **_request_**  
   [Request][1] object present api http request that sended;
- **_response_**  
   [Response][2] object that created or received from web.
- **_results_**  
  Parsed result in `json` format.

[0]: CallbackArgument
[1]: https://developer.mozilla.org/en-US/docs/Web/API/Request
[2]: https://developer.mozilla.org/en-US/docs/Web/API/Response
[3]: APIComponent
