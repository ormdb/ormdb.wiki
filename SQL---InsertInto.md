**`InserInto`** function copies data from one table and inserts into same or another table.

<br/>

**Definition**
```C#
namespace SQL {
    public class X {

        public static InsertInto InsertInto(Table.Base Table, 
                                            SQL.Select From){}

        public static InsertInto InsertInto(SQL.TempTable Table, 
                                            SQL.Select From){}
```

<br/>

**Remarks**

Make sure the order of the values is in the same order as the columns in the target table.

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates **regular insertion from select**.

```C#
var _sql = SQL.X.Select(_h.Const(2018).AS(_h.Year), 
                        _h.Id,
                        _h.Note,
                        _h.DocDate,
                        ).From(_h, _h.Year == 2017);

//copies records in 2017 into same table as 2018
SQL.X.InsertInto(_h, _sql).Execute(_cn);
```