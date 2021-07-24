This interface represent core methods for create and run BasisCore object.

```typescript
addFragment(selector: string): IBCWrapper;
addFragment(element: Element): IBCWrapper;
addFragment(param: any): IBCWrapper;
setOptions(options: IHostOptions): IBCWrapper;
run(): IBCWrapper;
setSource(
    sourceId: SourceId,
    data: any,
    options?: ISourceOptions
  ): IBCWrapper;
```

## Methods

- **_addFragment()_**  
   adding selected fragment of Html element to collection,that BasisCore object must create up on them.parameter can be:

  - **_string_**  
    Valid css selector like `div`, `#userId` or `span .myClass div#data`
  - **_element_**  
     Valid Html element of Type [Element][0]

- **_setOptions()_**  
   Setting options for to be created BasisCore object. For more information see [IHostOptions][1]

- **_run()_**  
  Create BasisCore object and start rendering process. after create BasisCore object, calling `addFragment()` method is illegal and rase error.

- **_setSource()_**  
  Add or update data source to created BasisCore object. calling this method, execute `run()` in background an create BasisCore object.
  - **_sourceId_**  
    Id or name of Source in `string` format
  - **_data_**  
    source object in `number`, `string`, `object` and `array`.In case of `number` or `string`, a new object with `value` field created and data store in that field.
  - **_options_**  
    options for source. for more information see [ISourceOptions][2]

[0]: https://developer.mozilla.org/en-US/docs/Web/API/Element
[1]: IHostOptions
[2]: ISourceOptions
