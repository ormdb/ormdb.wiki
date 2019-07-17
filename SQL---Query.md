**`QUERY`** statement is used to execution for multiple commands.

All Select, Insert, Delete, and Update commands (also free text sql commands) can be execute in same query. 

```C#
var _query = SQL.X.Query;

    _query.Delete(_h);
    _query.Delete(_l);

var _h_inserter = _query.Insert(_h, SetInitials:true);

for (n = 1; (n <= 100); n++) {
    var _row = _h_inserter.AddRow;
        _row(_h.Year) = 2017;
        _row(_h.Id) = 9999;
        _row(_h.Note) = "note - " + n.toString();
        _row(_h.DocDate) = now().ToString("yyyyMMdd");
        _row(_h.IsActive) = true;
}

var _row1 = _query.Update(_h, _h.Year == 2017).Values;
    _row1(_h.Id) = 9999;

    _query.ExecuteAsync(_cn).Wait();
```
>This example needs the [Example Header](Example-Header).

<br/>