![](https://secure.gravatar.com/avatar/94fac54dbff997be51b5dc0096e0d40b)

Welcome to OrmDb documentation Wiki pages. Here you will find all information you need to know better OrmDb and how you can work.

> This documentation is for latest version.

<div align="right">
 Please use the menu.  →
</div >

<br/>

## Download

OrmDB has no dependencies. You can [**DOWNLOAD**](https://github.com/ormdb/ormdb/releases) from releases, into your Bin folder and add it as Reference.

<br/>

## What is it?
OrmDB is a simple, fast and lightweight embedded .NET ORM tool which was inspired by the equivalent other tools.
OrmDB works across .NET ADO providers as shown below.

|Type             | Driver                              |
|-----------------|-------------------------------------|
|Ms SQL           | System.Data.SqlClient               |
|Postgre SQL      | Npgsql                              |
|MySQL / MariaDB  | MySql.Data                          |
|Oracle           | ODP.Net (Oracle ManagedDataAccess)  |

<br/>

## How to use
An example for selecting records with join:
```C#
var _sql = SQL.X.Select().From(_h, _h.Id=1234)
           .Skip(5).Top(10).OrderBy(_h.Id.DESC());
```

<br/>

## Where to use?
* All desktop/web applications need to communicate with a database 
* Multi database operation
* Multi client application
* .Net / Asp.Net / .Net Core / Asp.Net Core

<br/>

## Changelog

Change details for each release are documented in the [release notes](https://github.com/ormdb/ormdb/releases).

<br/>

## License

[MIT](http://opensource.org/licenses/MIT)

Copyright (c) 2017 - OrmDb