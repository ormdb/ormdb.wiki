**`Update`** method is used to update existing records in a table.

<br/>

**Definition**
```C#
namespace SQL {
    public class X {

        public static Update Update(Table.Base Table){}

        public static Update Update(Table.Base Table, 
                                    Table.Field Where){}
```

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates **regular update**.

```C#
var sql = SQL.X.Update(h, h.Id == 9999);

    var row = sql.Values;
        row(h.Note) = "new note";
        row(h.IsActive) = not h.IsActive;

_sql.Execute(cn);
```

<br/>

Following section demonstrates **multiple update**.

```C#
var sql = SQL.X.Query;

    var row1 = sql.Update(h, h.Id == 9999).Values;
        row1(h.Note) = "new note";

    var row2 = sql.Update(l, l.Id == 9999).Values;
        row2(l.Note) = "new note";

_sql.Execute(cn);
```

<br/>

Following section demonstrates **update with join**.

```C#
var sql = SQL.X.Update(h);
    sql.InnerJoin(l, (l.Year == h.Year) & (l.Id == h.Id) );
    sql.Where = (l.LineId > 3);

    var row = sql.Values;
        row(h.IsActive) = not h.IsActive

_sql.Execute(cn);
```
>This sample updates the header records which contain DocumentLine that is greather than 3 in lines-table.

<br/>