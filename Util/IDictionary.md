Generic type for represent dictionary of type `TValue`. Type of key always is `string`.

```typescript
export default interface IDictionary<TValue> {
  [Key: string]: TValue;
}
```
