Obtains [TableColumnSchema-Information] according to provider for specified [Table] via [Database] connected.

<br/>

**Definition**
```C#
namespace Connection {
    public class DDL {

        public List<SchemaTableColumnInfo> GetTableColumns(Table.Base Table){}
        public List<SchemaTableColumnInfo> GetTableColumns(string TableName){}
```

<br/>

**Return**

| COLUMN_INFO     | Description                                                              |
|-----------------|--------------------------------------------------------------------------|
|Catalog          | Table qualifier                                                          |
|Schema           | Name of schema that contains the table.                                  |
|Table            | Table name.                                                              |
|Name             | Column name.                                                             |
|Ordinal          | Column identification number.                                            |
|AllowDBNull      | Nullability of the column.                                               |
|DefaultValue     | Default value of the column.                                             |
|NumericPrecision | Precision of approximate numeric fields. This value describes the Maximum length, in characters, for binary data, character data, or text and image data.                                         |
|NumericScale     | Scale of approximate numeric data.                                       |
|IsKey            | Is Column in primary-key.                                                |
|DataTypeName     | Database type name of the column.                                        |
|DataType         | .Net system type of the column.                                          |
|TableFieldType   | Table definition type of the column.                                     |

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates reading the columns of a table **by its instance**.

```C#
foreach (var _col in _cn.DDL.GetTableColumns(_h))
    Debug.WriteLine($"{_col.Catalog}.{_col.Schema}.{_col.Table}.{_col.Name}");

```

<br/>

Following section demonstrates reading the columns a of table **by its name**.

```C#
foreach (var _colin _cn.DDL.GetTableColumns("table_name"))
    Debug.WriteLine($"{_col.Catalog}.{_col.Schema}.{_col.Table}.{_col.Name}");
```
