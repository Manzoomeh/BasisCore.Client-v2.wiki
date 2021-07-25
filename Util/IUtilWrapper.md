This interface expose some helper methods.

```typescript
export default interface IUtilWrapper {
  cloneDeep<T>(obj: T): T;
  defaultsDeep<T>(data: Partial<T>, defaults: Partial<T>): T;
  getLibAsync(objectName: string, url: string): Promise<any>;
  toNode(rawHtml: string): DocumentFragment;
  getComponentAsync(context: IContext, key: string): Promise<any>;

  source: ISourceWrapper;
}
```

## Properties

- **_source_**  
   Get an instance of [ISourceWrapper][3] object.

## Methods

- **_cloneDeep()_**  
   Create deep clone copy of object passed as parameter.

- **_defaultsDeep(data,defaults)_**  
   This method create deep clone copy of `data` object and set default value for those fields that present in `defaults` object and not set in `data` object.

- **_getLibAsync(objectName,url)_**  
   this method check for object that her name send as `objectName`. if object already exist (not `undefined` or `null`) return it. otherwise load script from `url` and add to [DOM][0] as `script` tag. then return object. this method wait until script loaded.

- **_toNode(rowHtml)_**  
   Create [DocumentFragment][1] from `rawHtml` and return it.

- **_getComponentAsync(context,key)_**
  Finding component class by search `key` in `context` related repository and return new instance of it. for more information about `context` visit [IContext][2].

[0]: https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
[1]: https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment
[2]: IContext
[3]: ISourceWrapper
