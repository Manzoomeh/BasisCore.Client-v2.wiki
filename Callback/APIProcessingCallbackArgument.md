class that use in send data to `OnProcessing` callback in BasisCore [API Component][3]. this class inherit from [CallbackArgument][0].

```typescript
export declare type APIProcessingCallbackArgument = CallbackArgument & {
  request: Request;
  response: Promise<Response> | Response;
};
```

## properties:

- **_request_**  
   [Request][1] object present api http request that must be send;
- **_response_**  
   [Response][2] object that must create or receive from web. this property accept [Promise][4] object for asynchronous process.

[0]: CallbackArgument
[1]: https://developer.mozilla.org/en-US/docs/Web/API/Request
[2]: https://developer.mozilla.org/en-US/docs/Web/API/Response
[3]: APIComponent
[4]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
