**`Delete`** method is used to delete existing records in a table.

<br/>

**Definition**
```C#
namespace SQL {
    public class X {

        public static Delete Delete(Table.Base Table,
                                    bool OptimizeTable = false){}

        public static Delete Delete(Table.Base Table,
                                    Table.Field Where,
                                    bool OptimizeTable = false){}
```

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates **regular deletion**.

```C#
SQL.X.Delete(_h, _h.Id == 9999).Execute(_cn);
```

<br/>

Following section demonstrates **multiple deletion**.

```C#
var _sql = SQL.X.Query();
    _sql.Delete(_h, _h.Id == 9999);
    _sql.Delete(_l, _l.Id == 9999);

    _sql.Execute(_cn);
```

<br/>

Following section demonstrates **deletion with join**.

```C#
var _sql = SQL.X.Delete(_h);
    _sql.InnerJoin(_l, (_l.Year == _h.Year) & (_l.Id == _h.Id) );
    _sql.Where = (_l.LineId > 3);

    _sql.Execute(_cn);
```
>This sample deletes the header records which contain DocumentLine that is greather than 3 in lines-table.

<br/>
