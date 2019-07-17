To retrieve data using a **`DataTableReader`**, create an instance of a SQL.IQueryable object, and then create a reader by calling **`ExecuteReader`** to retrieve rows from a data source. The **`DataTableReader`** provides an **unbuffered** stream of data that allows procedural logic to efficiently process results from a data source sequentially. 

>The DataTableReader is a good choice when you're retrieving large amounts of data because the data is not cached in memory.


|Operation                                        |DataTable            |DataTableReader|
|-------------------------------------------------|---------------------|---------------|
|Schema Information                               | Yes                 | Yes           |
|CRUD operations can be operate as offline.       | Yes                 | No            |
|Moving the cursor on the records.                | Yes                 | No            |
|Getting RecordCount                              | Yes                 | No            |
|ToDataTable support                              | Yes                 | No            |
|Reading By One Binded-Field-Info                 | No                  | Yes           |
|Cursor Mode                                      | READ_ONLY or UPDATE | FORWARD_ONLY  |

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following example iterates through a DataReader object and returns two columns from each row.

```C#
var _sql = SQL.X.Select(_h.Note, _h.DocDate).From(_h);
var _dr = _sql.ExecuteReader(_cn);
```

<br/>

>iterate by field-name
```C#
foreach (var _r in _dr) {
    var _note = _r("Note").ToString();
    var _date = _r("DocDate").ToDateTime();
}
```

<br/>

>iterate by field-info. (faster than before) <= **REGULAR**
```C#
foreach (var _r in _dr) {
    var _note = _r(_h.Note).ToString();
    var _date = _r(_h.DocDate).ToDateTime();
}
```

<br/>

>iterate by selection index info. (faster than before)
```C#
foreach (var _r in _dr) {
    var _note = _r(0).ToString();
    var _date = _r(1).ToDateTime();
}
```

<br/>

>iterate by binded-field. (faster than before)
```C#
var _f1 = _dr.Field(_h.Note);
var _f2 = _dr.Field(_h.DocDate);

foreach (var _r in _dr) {
    var _note = _f1.ToString();
    var _date = _f2.ToDateTime();
}
```

<br/>

|Reading By             | Performance    | Memory Consumption          |
|-----------------------|----------------|-----------------------------|
|field-name             | 0.0000057 ms   | new instance for per field  |
|field-info             | 0.0000035 ms   | new instance for per field  (REGULAR)|
|index info             | 0.0000028 ms   | new instance for per field  |
|binded                 | 0.0000025 ms   | one instance for all fields |

> Record Count= 1200, Network= CAT6 gigabit, Server= MsSQL 2016



<br/>