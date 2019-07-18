**`Select`** method is used to select data from a database. 

You can access each column of the returned row by passing the name or ordinal number of the column to the [DataReader](DataReader) or [DataTable](DataTable). 

>Please read [DataReader](DataReader) or [DataTable](DataTable) for further information.

<br/>

**Definition**
```C#
namespace SQL {
    public class X {

        public static Select Select(params Table.Field[] items){}
```

<br/>

**Examples**

>Examples shown below needs the [Example Header](Example-Header).
>All SQL statments uses [DataReader](DataReader) or [DataTable](DataTable).

<br/>

Following section demonstrates **Reqular Select**.
```C#
var _sql = SQL.X.Select(_h.Year, _h.Id).From(_h);

// ... Read by [DataReader] or [DataTable]
```
<br/>

Following section demonstrates using **Conditional Where** clause.
```C#
var _sql = SQL.X.Select(_h.Year, _h.Id).From(_h);
    _sql.Where = (_h.Year == 2017)

var _onlyActive = true;
if( _onlyActive ){
    _sql.Where = _sql.Where & (_h.IsActive == true)
}

// ... Read by [DataReader] or [DataTable]
```
<br/>

Following section demonstrates using **JOIN** clause.
```C#
var _sql = SQL.X.Select().From(_h).LeftJoin(_l, _l.Year==_h.Year & _l.Id == _h.Id )
    _sql.Where = _h.Year.In(new[] {2018, 2019}) &
                 _h.Id.IsNotNull();

// ... Read by [DataReader] or [DataTable]
```
<br/>

Following section demonstrates using **JOIN** clause.
```C#
var _sql = SQL.X.Select().From(_h);
    _sql.LeftJoin(_l, (_l.Year == _h.Year) & (_l.Id == _h.Id) )
    _sql.Where = _h.Year.In(new[] {2018, 2019}) &
                 _h.Id.IsNotNull();
    _sql.Skip(5).Top(10);
    _sql.OrderBy(_h.Year);

// ... Read by [DataReader] or [DataTable]
```

<br/>

Following section demonstrates using **GROUP BY** clause.
```C#
var _yr_min = _h.Year.MIN().AS("_date_min");
var _yr_max = _h.Year.MAX().AS("_date_max");

var _sql = SQL.X.Select(_h.Id, _yr_min, _yr_max).From(_h).GroupBy(_h.Id);

// ... Read by [DataReader] or [DataTable]
```

<br/>

Following section demonstrates using **UNION** clause.
```C#
var _union= SQL.X.Union();
    _union.RemoveDuplicates = true;

    _union.Select().From(_h, _h.Id == 1000).Top(1).OrderBy(_h.Id);
    _union.Select().From(_h, _h.Id == 2000).Top(1).OrderBy(_h.Id);

var _sql = _union.OrderBy(h.DocDate)

// ... Read by [DataReader] or [DataTable]
```

<br/>

Following section demonstrates using **SUB SELECT** clause.
```C#
var _q1 = SQL.X.Select().From(_h, _h.Id == 1000).ToSubQuery();
var _q2 = SQL.X.Select().From(_h, _h.Id == 2000).ToSubQuery();

var _sql = SQL.X.Select();
    _sql.From(_q1);
    _sql.LeftJoin(_q2, _q2(_h.Id) == _q1(_l.Id));
    _sql.Where = (_q1(_h.Year) == 2017);

// ... Read by [DataReader] or [DataTable]
```

<br/>

Following section demonstrates using **SUB SELECT** in a **WHERE** block.
```C#
var _q1 = SQL.X.Select(_h.DocumentId.DISTINCT()).From(_h, _h.Id == 1000).ToSubQuery();

var _sql = SQL.X.Select().From(_q1, h.Id == _q1);

// ... Read by [DataReader] or [DataTable]
```
