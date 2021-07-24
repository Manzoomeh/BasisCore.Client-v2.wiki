This interface contains options for config BasisCore object

```typescript
export default interface IHostOptions {
  debug: boolean;
  autoRender: boolean;
  serviceWorker: boolean;
  settings: IDictionary<string | any | IConnectionSetting>;
  sources: IDictionary<SourceData>;
  dbLibPath: string;
  repositories: IDictionary<string>;
}
```

## Properties

- **_debug_**  
   Determine that extra information about rendering display in console (`true`) or not (`false`)

- **_autoRender_**  
   Determine page start rendering after load complete (`true`) or not (`false`)

- **_serviceWorker_**  
   Determine Page be controlled by [ServiceWorker][0] (`true`) or not (`false`)

- **_settings_**  
   Key/Value pair [dictionary][2] of user define or system define setting. value can be `string`, [IConnectionSetting][1] or `any`

- **_sources_**  
  Key/Value pair [dictionary][2] of user defined inlineSource. for more information see [SourceData][3]

- **_dbLibPath_**  
   Url of library for query over data. BasisCore Use [alasql][4] as default.

- **_repositories_**  
   Key/Value pair [dictionary][2] of user define library url that use by BasisCore user component system. For moore information visit [User define Component][5]

[0]: https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker
[1]: IConnectionSetting
[2]: IDictionary
[3]: SourceData
[4]: https://github.com/agershun/alasql
[5]: UserDefineComponent
