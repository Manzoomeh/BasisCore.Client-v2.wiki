Interface that determine options for source.

```typescript
export default interface ISourceOptions {
  mergeType?: MergeType;
  keyFieldName?: string;
  statusFieldName?: string;
}
```

## Properties

- **_mergeType_**  
   Determine type of concatenate in new data receive for already exist old data. For more information, see [MergeType][0]

- **_keyFieldName_**  
   Determine name of key filed in object array. if key not set, object reference used for check equality.

- **_statusFieldName_**  
   Determine name of status filed in object array. default value is `null`. status filed

[0]: MergeType
