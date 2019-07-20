**`Insert`** method is used to insert new records to a table.

<br/>

**Definition**
```C#
namespace SQL {
    public class X {

        public static Insert Insert(Table.Base Table,
                                    bool SetInitials = false){}
```
<br/>

**Remarks**

Some columns need to be inserted with their default/initial values. **`SetInitials`** parameter is set **`true`** for setting columns with their initial-value. This parameter is **`false`** by default.

Columns which are specified **`SetInitials = true`**, accepts values shown below.

|ColumnType    |.NET type                                                                |Value         |
|--------------|-------------------------------------------------------------------------|--------------|
|ColumnString  |`System.String`                                                          |String.Empty  |
|ColumnNumeric |Any .NET numeric types such as `int`, `sigle`, `double`, `decimal` etc.  |0             |
|ColumnBoolean |`System.Boolean`                                                         |false         |
|ColumnBinary  |`System.Byte[]`                                                          |x0            |
|ColumnRef     |Reference for `User PreDefined` column                                   |depends on reference ColumnType|

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).

<br/>

Following section demonstrates **single table insertion**. DocDate is accepted as 0(zero).

```C#
var _sql = SQL.X.Insert(_h, SetInitials:true);

for (n = 1; (n <= 100); n++) {
    var _row = _sql.AddRow();
        _row(_h.Year) = 2017;
        _row(_h.Id) = 1000;
        _row(_h.Note) = "Note -" + n.toString();
        //_row(_h.DocDate) = now().ToString("yyyyMMdd");
}

_sql.Execute(_cn);
```
> In this sample, the column **`h.EnteredDate`** was not specified. Sql engine of **`OrmDb`** sets the column with its inital value according to its type.

<br/>

Following section demonstrates **multiple table insertion**.

```C#
var _sql = SQL.X.Query();

// Deleting old records...
sql.Delete(_h);
sql.Delete(_l);

// Inserting new records...
var _h_inserter = sql.Insert(_h);
var _l_inserter = sql.Insert(_l);

for (n = 1; n <= 100; n++) {
   var _year = 2017;
   var _id= 1000;
   var _note= "Note -" + n.toString();

    // Appending a new row to HEADER.
    var _head = _h_inserter.AddRow();
        _head(_h.Year) = _year;
        _head(_h.Id) = _id;
        _head(_h.Note) = _note;
        _head(_h.DocDate) = now().ToString("yyyyMMdd");

    for (m = 1; (m <= 3); m++) {
        // new row is being appended to DETAIL.
        var _line = _l_inserter.AddRow();
            _line(_l.FiscalYear) = _year;
            _line(_l.CompanyId) = _id;
            _line(_l.LineId) = m;
            _line(_l.Note) = _note;
    }
}

// All commands in query, are being executed as batch.
sql.Execute(_cn)

```