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
var sql = SQL.X.Insert(h, SetInitials:true);

for (n = 1; (n <= 100); n++) {
    var row = sql.AddRow();
        row(h.Year) = 2017;
        row(h.Id) = 1000;
        row(h.Note) = "Note -" + n.toString();
        //row(h.DocDate) = now().ToString("yyyyMMdd");
}

sql.Execute(_cn);
```
> In this sample, the column **`h.EnteredDate`** was not specified. Sql engine of **`OrmDb`** sets the column with its inital value according to its type.

<br/>

Following section demonstrates **multiple table insertion**.

```C#
var sql = SQL.X.Query();

// Deleting old records...
sql.Delete(h);
sql.Delete(l);

// Inserting new records...
var header_inserter = sql.Insert(h);
var line_inserter = sql.Insert(l);

for (n = 1; n <= 100; n++) {
   var year = 2017;
   var id= 1000;
   var note= "Note -" + n.toString();

    // Appending a new row to HEADER.
    var head = header_inserter.AddRow();
        head(h.Year) = year;
        head(h.Id) = id;
        head(h.Note) = note;
        head(h.DocDate) = now().ToString("yyyyMMdd");

    for (m = 1; (m <= 3); m++) {
        // new row is being appended to DETAIL.
        var line = line_inserter.AddRow();
            line(l.FiscalYear) = year;
            line(l.CompanyId) = id;
            line(l.LineId) = m;
            line(l.Note) = note;
    }
}

// All commands in query, are being executed as batch.
sql.Execute(cn)

```