This class represent simple data source.

```typescript
export default class Data {
  public readonly rows: Array<any>;
  public readonly id: SourceId;
  public readonly options?: ISourceOptions;

  constructor(id: SourceId, data: any, options?: ISourceOptions);
}
```

## Properties

- **_rows_**  
   Store array of data object.

- **_id_**  
   Determine name of data source.

- **_options_**  
   object of type [ISourceOptions][0], that determine options for data source.

## Methods

- **_ctor(id,data,options)_**  
  Create `Data` object.

  - **_id_**  
    Name of `data` object.

  - **_data_**  
    Data that present with new `Data` object.
  - **_options_**  
     object of type [ISourceOptions][6], that determine options for new `Data` object.

[0]: ISourceOptions
