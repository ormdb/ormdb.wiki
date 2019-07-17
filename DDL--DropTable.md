**`DropTable`** is used to drop an existing table in a database.

<br/>

**Definition**
```C#
namespace Connection {
    public class DDL {

        public List<string> DropTable(IEnumerable<Table.Base> Tables,
                                      bool OnlyGenerateScript = false){}

        public List<string> DropTable(IEnumerable<string> TableNames,
                                      bool OnlyGenerateScript = false){}

        public string DropTable(Table.Base Table,
                                bool OnlyGenerateScript = false){}

        public string DropTable(string TableName,
                                bool OnlyGenerateScript = false){}
```
<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates how to drop table.

```C#
_cn.DDL.DropTable(_h);             // single table by instance

_cn.DDL.DropTable({_h, _l});       // multi table by instance

_cn.DDL.DropTable("table1");       // single table by name

```

Following section demonstrates how to generate **`DROP TABLE`** script.

```C#
var _script = _cn.DDL.DropTable(_h, true);
```
