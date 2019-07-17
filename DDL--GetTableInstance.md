**`GetTableInstance`** is used to initialize the instance of **[Table.Base.Generic]**, according to table-information in database.

<br/>

**Definition**
```C#
namespace Connection {
    public class DDL {

        public Table.Base.Generic GetTableInstance(string TableName){}

```
<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates generating the instance of the table.

```C#

var _tb = _cn.DDL.GetTableInstance("table1");

```

<br/>

Following section demonstrates reading the informations from table-instance.

```C#
// Reading table columns...
foreach ( var _col in _tb.GetFields() ){
    Debug.WriteLine($"{_col.Catalog}.{_col.Schema}.{_col.Table}.{_col.Name}");
}

// Reading table indexes...
foreach ( var _index in _tb.Indexes ){

    Debug.WriteLine($"{_index.Name}, is primary={_index.IsPrimary}");

    Debug.WriteLine($"Columns");
    Debug.WriteLine($"----------------------------");

    foreach (var _column in _index.Columns){
        Debug.WriteLine($"{_column .Name} {(_index.IsDescending? "DESC" : "ASC")}");
    }
}

// Serializing table...
var _data = _tb.Serialize();

// Initializing a new table instance from serialized string
var _new_instance = Table.Base.Deserialize(_data);

```
