**`DataTable`** is similar to [DataReader](DataReader). Main difference is **`DataTable`** retrieves the all records from server to local memory. In this way you can operate the **CRUD** operations as offline and then modifications can be send to the server as bulk.

>Please read [DataReader](DataReader) for the differences with **DataTable**.



<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates **reading by DataTable**.
```C#
var _sql = SQL.X.Select(_h.Note, _h.DocDate).From(_h);
var _dt = _sql.Execute(_cn);

    foreach (var _r in _dt) {
        var _note = _r(_h.Note).ToString();
        var _date = _r(_h.DocDate).ToDateTime();
    }
    var _record_count = _dt.count();
```

<br/>

Following section demonstrates **CRUD** operation using by **DataTable**.
```C#
var _sql = SQL.X.Select().From(_h);
var _dt = _sql.Execute(_cn, ForUpdate:true);

// deleting the row at position 1
_dt.Delete(1);

// updating the row at position 5
_dt(5, _h.Note)="NEW VALUE";

// appending new row.
var _row = _dt.AddRow();
    _row(_h.Year)=2017;
    _row(_h.Id)=1000;
    _row(_h.Note)="REC-01872-HF";
    _row(_h.Date)=(int)Now.ToString("yyyyMMdd");
    _row(_h.IsActive)=false;

// datatable modification is being pushed to the server.
_dt.Update();
```