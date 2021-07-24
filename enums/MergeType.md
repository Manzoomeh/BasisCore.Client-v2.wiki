Determine type of concatenate in new data receive for already exist old data.

```typescript
export enum MergeType {
  replace,
  append,
}
```

| Value     | Description                                                                                                                                |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `replace` | Replace old Data with new received Data                                                                                                    |
| `append`  | Update old data with append received data by using `key` and `status` fields. possible action is `adding`, `editing` and `deleting` record |
