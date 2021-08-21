This interface expose some source related helper methods.

```typescript
export default interface ISourceWrapper {
  sortAsync(source: ISource, sort: string, context: IContext): Promise<ISource>;

  filterAsync(
    source: ISource,
    filter: string,
    context: IContext
  ): Promise<any[]>;

  isNullOrEmpty(data: string): boolean;

  runSqlAsync(
    source: ISource,
    sql: string,
    context: IContext
  ): Promise<ISource>;

  data(id: SourceId, data: any, options?: ISourceOptions): Data;
  new (id: SourceId, data: any, options?: ISourceOptions): ISource;
}
```

## Methods

- **_sortAsync(source,sort,context)_**  
   Apply `sort` as [SQL order clauses][2] over the `source` and return objects as new array. this method use dbLib for execute query.

  - **_source_**  
    source as [ISource][0] object.

  - **_sort_**  
    `string` that present SQL order clauses.

  - **_context_**  
    [IContext][1] that represent current rendering context.

- **_filterAsync(source,filter,context)_**
  Apply `filter` as [SQL where clauses][3] over the `source` and return objects as new array. this method use dbLib for execute query.

  - **_source_**  
    source as [ISource][0] object.

  - **_filter_**  
    `string` that present SQL where clauses.

  - **_context_**  
    [IContext][1] that represent current rendering context.

- **_runSqlAsync(source,sql,context)_**
  Apply `sql` as [SQL query][4] over the `source` and return objects as new array. this method use dbLib for execute query.

  - **_source_**  
    source as [ISource][0] object.

  - **_sql_**  
    `string` that present SQL query.

  - **_context_**  
    [IContext][1] that represent current rendering context.

- **_data(id,data,options)_**  
   Create [Data][5] object from input parameters

  - **_id_**  
    Name of new [Data][5] object.

  - **_data_**  
    Data that present with new [Data][5] object.

  - **_options_**  
     object of type [ISourceOptions][6], that determine options for new [Data][5] object.

- **_new(id,data,options)_**  
   Create [ISource][0] object from input parameters

  - **_id_**  
    Name of new [ISource][0] object.

  - **_data_**  
    Data that present with new [ISource][0] object.

  - **_options_**  
     object of type [ISourceOptions][6], that determine options for new [ISource][0] object.

[0]: ISource
[1]: IContext
[2]: https://www.w3schools.com/sql/sql_orderby.asp
[3]: https://www.w3schools.com/sql/sql_where.asp
[4]: https://www.w3schools.com/sql/sql_syntax.asp
[5]: Data
[6]: ISourceOptions
