You can use the field-types as shown below, in the table definitions by **OrmDB**.


|FieldType    |.NET type                                                                |
|-------------|-------------------------------------------------------------------------|
|FieldString  |`System.String`                                                          |
|FieldNumeric |Any .NET numeric types such as `int`, `sigle`, `double`, `decimal` etc.  |
|FieldBoolean |`System.Boolean`                                                         |
|FieldBinary  |`System.Byte[]`                                                          |
|FieldRef     |Reference for `User PreDefined` field                                    |

### FieldString
is used for text type, only `Length` property can be specified for this type.

```C#
    [FieldString(10)]public Field TextField;
```

### FieldNumeric

is used for all numeric types, `Precision` and `Scale` properties can be specified for this type.

```C#
    [FieldString(15, 2)]public Field NumericField;
```

### FieldBoolean

is used for bool type, no additional properties can be specified for this type.

```C#
    [FieldBoolean()]public Field NumericField;
```

### FieldBinary

**`System.Byte[]`** or **`Long Text`** are stored as **`FieldBinary`** in database, and `Length` properties cannot be specified for this type.

```C#
    [FieldBinary()]public Field BinaryField;
```

### FieldRef

is used for repeated field types and `Length` properties cannot be specified for this type.

```C#
    [FieldRef(<ref_field>)]public Field BinaryField;
```

### System.Date

.Net types such as **`System.Date`** or **`System.TimeSpan`**,  are stored as **`FieldNumeric`** in database. By using this approach **`System.Date`** fields can be sorted easily by all database engines.

```C#
    DateTime _long_date = Now.ToString("yyyMMdd");
```