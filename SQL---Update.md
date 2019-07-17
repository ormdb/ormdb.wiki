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
var _sql = SQL.X.Update(_h, _h.Id == 9999);

    var _row = _sql.Values;
        _row(_h.Note) = "new note";
        _row(_h.IsActive) = not _h.IsActive;

_sql.Execute(_cn);
```

<br/>

Following section demonstrates **multiple update**.

```C#
var _sql = SQL.X.Query;

    var _row1 = _sql.Update(_h, _h.Id == 9999).Values;
        _row1(_h.Note) = "new note";

    var _row2 = _sql.Update(_l, _l.Id == 9999).Values;
        _row2(_l.Note) = "new note";

_sql.Execute(_cn);
```

<br/>

Following section demonstrates **update with join**.

```C#
var _sql = SQL.X.Update(_h);
    _sql.InnerJoin(_l, (_l.Year == _h.Year) & (_l.Id == _h.Id) );
    _sql.Where = (_l.LineId > 3);

    var _row = _sql.Values;
        _row(_h.IsActive) = not _h.IsActive

_sql.Execute(_cn);
```
>This sample updates the header records which contain DocumentLine that is greather than 3 in lines-table.

<br/>