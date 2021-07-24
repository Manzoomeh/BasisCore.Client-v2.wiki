# IBCWrapperFactory

This interface extend [IBCWrapper][0] interface.

```typescript
export default interface IBCWrapperFactory extends IBCWrapper {
  all: Array<IBCWrapper>;
  global: IBCWrapper;
}
```

## Properties

- `all`  
   represent all instance of BasisCore object that created by [$bc][1]

- `global`  
   represent global or default BasisCore object that create by [$bc][1] indirectly

[0]: IBCWrapper

[1]:[bc]
