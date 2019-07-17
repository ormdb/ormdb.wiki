Obtains database [Table-Information] according to provider via [Database] currently connected.

<br/>

**Definition**
```C#
namespace Connection {
    public class DDL {

        public List<SchemaTableInfo> GetTables(string TableName = null){}
```
<br/>

**Return**

| SchemaTableInfo | Description                                                              |
|-----------------|--------------------------------------------------------------------------|
| Catalog         | Database or Catalog name which has the table.                            |
| Schema          | Name of schema that contains the table.                                  |
| Table           | Table name.                                                              |

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates retrieving the tables from database.

```C#
var _tables = _cn.DDL.GetTables();

var _table_count = _tables.Count;

foreach (var _table in _tables) {
    System.Diagnostics.Debug.WriteLine($"{_table.Catalog}.{_table.Schema}.{_table.Name}");
}

```