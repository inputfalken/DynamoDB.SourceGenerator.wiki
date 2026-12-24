```mermaid
flowchart LR
    a["1. Update<br>the project"] --> b["2. Fix<br>build errors"] --> c["3. Check<br>saved items"] --> d["4. Check<br>changed behavior"] --> e["5. Deploy"]
```

A clean build is not enough. These changes only show when the application runs:

| You use | Effect | Step |
|---|---|---|
| `AttributeName = "..."`, `[DynamoDBVersion("...")]` or `\\` in a name | **Can lose data:** saved under another name | [3](#3-check-saved-items) |
| A converter that inherits its interface, or `[DynamoDBIgnore]` on a property that hides another | **Can lose data:** saved in another way, or not at all | [3](#3-check-saved-items) |
| `SET {db.Home}` where `Home` is your own type | Saved under another name | [3](#3-check-saved-items) |
| `DateTime` in UTC | Saved text changes, which matters in keys | [4](#utc-dates-stay-utc) |
| Enums based on `long`, `ulong` or `uint` | Large values were cut in 2.x, and are now saved correctly | [4](#enum-numbers-are-no-longer-cut) |
| `SortedSet<string>` | Sorted in another way | [4](#sorted-sets-of-strings-no-longer-depend-on-the-culture) |
| An interface that inherits another, as `ArgumentType` or in it | More members are included | [4](#inherited-interface-members-are-included) |
| Items with values of another type than the member | Throws instead of reading `null` or an empty collection | [4](#values-that-cant-be-read-throw) |
| A converter for a class that returns a default for `NULL` | Nullable members are `null` instead | [4](#null-is-read-as-null) |
| `AWSConfigs.InitializeCollections = true` | `NULL` is no longer read as an empty collection | [4](#initializecollections-no-longer-hides-values) |

## 1. Update the project

```diff
- <TargetFramework>net8.0</TargetFramework>
+ <TargetFramework>net10.0</TargetFramework>

- <PackageReference Include="DynamoDBGenerator" Version="2.1.6" />
- <PackageReference Include="DynamoDBGenerator.SourceGenerator" Version="2.1.6" />
+ <PackageReference Include="DynamoDBGenerator" Version="3.0.0" />
+ <PackageReference Include="DynamoDBGenerator.SourceGenerator" Version="3.0.0" />
```

- On .NET 8 or 9, keep **both** packages on 2.x. If 2.1.6 then gives the warning `CS9057`, it needs a newer .NET SDK.
- If you reference `AWSSDK.DynamoDBv2` directly, use 4.1.100.1 or later.
- In a library, add `PrivateAssets="all"` to the reference to `DynamoDBGenerator.SourceGenerator`. Otherwise projects that use the library also get the generator.

## 2. Fix build errors

Errors from the generator have the code `DYNAMODBGEN001`. Fix these first, because they cause others.

### Renamed enum option

> 'EnumConversion' does not contain a definition for 'Integer'

```diff
- [DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Integer)]
+ [DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Number)]
```

### Keys must match what a table can have

> 'Active' can not be a key, because 'bool' is not stored as a string, number or binary value. [...]

> A table can only have one partition key, but several members have its attribute: Id, Email

> The index name 'By customer' is not valid, [...]

DynamoDB does not allow these, so correct the attributes to match your table. See [Keys](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Keys#what-can-be-a-key).

```csharp
// Before
[DynamoDBHashKey]
public string Id { get; set; }
[DynamoDBHashKey]
public string Email { get; set; }

// After
[DynamoDBHashKey]
public string Id { get; set; }
[DynamoDBGlobalSecondaryIndexHashKey("ByEmail")]
public string Email { get; set; }
```

### Settings and types that did nothing are errors

> 'StoreAsEpoch' on 'Created' is not supported, remove it

> 'object?' is not supported, add a custom converter for it

- **Settings:** 2.x ignored `Converter`, `StoreAsEpoch` and `StoreAsEpochLong`. Remove them, and items are saved as before.
- **Types:** 2.x lost the value of types such as `object`, `Version` and classes that inherit `List<T>`. Ignore the member, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that also handles items saved by 2.x.

```csharp
// Before
[DynamoDBProperty("CreatedAt", StoreAsEpoch = true)]
public DateTime Created { get; set; }
public object? Extra { get; set; }

// After
[DynamoDBProperty("CreatedAt")]
public DateTime Created { get; set; }
[DynamoDBIgnore]
public object? Extra { get; set; }
```

### Members can't share an attribute name

> 'Person' has several members with the attribute name 'Name': First, Name

2.x only saved one of them: the last one, or the inherited one.

- **Different values:** give the others their own name, and make them nullable because saved items don't have them.
- **Same value:** ignore the computed member.

```csharp
// Before
[DynamoDBProperty("Name")]
public string First { get; set; }
public string Name { get; set; }

[DynamoDBHashKey("pk")]
public string Id { get; set; }
public string pk => Id;

// After
[DynamoDBProperty("FirstName")]
public string? First { get; set; }
public string Name { get; set; }

[DynamoDBHashKey("pk")]
public string Id { get; set; }
[DynamoDBIgnore]
public string pk => Id;
```

> [!WARNING]
> If the computed member changes the value, as in `pk => Id.ToLowerInvariant()`, items have the changed value. Set `Id` to that value before you ignore `pk`. Otherwise existing items are not found.

### Constructor defaults no longer replace saved values

> 'Account' has no constructor that takes the values that are read and assigns them to their members. [...]

2.x saved `Count` as `5`, but read it as `1`. Mark the constructor, or ignore the member.

```csharp
// Before
public Account(int count = 1) => Count = count;
public int Count { get; }

// After
[DynamoDBMarshallerConstructor]
public Account(int count = 1) => Count = count;
public int Count { get; }
```

Items without `Count` were read as `1`, but now throw. If you have such items, make it nullable:

```csharp
[DynamoDBMarshallerConstructor]
public Account(int? count = 1) => Count = count ?? 1;
public int? Count { get; }
```

Parameters that are passed on give the same error:

- With `this(...)`, mark the constructor that assigns the member directly.
- With `base(...)`, add `init` to the member in the base class.

> [!WARNING]
> The build doesn't see all of these, such as types from another assembly, or a second constructor of a record that only validates its parameter. Save and read such a type once, and check its read-only members.

The same error is given for a read-only member of a record when the parameter with its name is not stored, because 2.x lost the value.

```csharp
// Before
public partial record Order(string Id, int Count)
{
    public int Count { get; }
}

// After
public partial record Order(string Id, int Count)
{
    public int Count { get; } = Count;
}
```

### A converter class handles one type

> The converter 'MyConverter' handles several types, use one converter for each

2.x only used the first type, and saved the other as an object with all its members. Split the class:

```csharp
// Before
public class MyConverter : IReferenceTypeConverter<Uri>, IReferenceTypeConverter<Version> { /* ... */ }

// After
public class UriConverter : IReferenceTypeConverter<Uri> { /* ... */ }
public class VersionConverter : IReferenceTypeConverter<Version> { /* ... */ }
```

> [!WARNING]
> If you add the second converter to your `AttributeValueConverters`, it must also read items saved by 2.x. For your own types, leave it out to save items as before.

### A list as `ArgumentType` is one value

> 'Post.ListstringValues' does not contain a definition for 'Count'

`arg` is now the whole list, so `arg.Count` is gone. The same goes for `arg.Value` of a nullable value. Send the count as a value of its own.

```csharp
// Before
[DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof(List<string>))]

// After
[DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof((List<string> Tags, int Count)))]
```

## 3. Check saved items

These changes build without errors. The samples keep your items as they are, so 2.x and 3.0.0 can run at the same time. The exception is [updates](#updates-use-the-name-of-the-member).

> [!IMPORTANT]
> If you change the items instead, stop 2.x, correct them and then start 3.0.0. If you skip this, nullable members with a changed name are read as `null`, and the next save of the whole item removes the old value.

### Names are used as written

2.x ignored `AttributeName` and the name in `[DynamoDBVersion("...")]`, and read `\\t` in a name as a tab.

```csharp
// Before: 2.x saves "Email", 3.0.0 saves "Mail"
[DynamoDBProperty(AttributeName = "Mail")]
public string Email { get; set; }

// Before: 2.x saves a tab between a and b, 3.0.0 saves a\tb
[DynamoDBProperty("a\\tb")]
public string Total { get; set; }

// After: both are saved as in 2.x
public string Email { get; set; }

[DynamoDBProperty("a\tb")]
public string Total { get; set; }
```

### Updates use the name of the member

2.x used the name of the type for members of your own types, and `ValueTuple` for tuples. The code stays the same, but stop 2.x and move the value from `Address` to `Home` in items that were updated like this.

```csharp
public Address Home { get; set; }

(db, arg) => $"SET {db.Home} = {arg.Home}" // 2.x sets "Address", 3.0.0 sets "Home"
```

- If the type also has a member named `Address`, 2.x replaced its value. Check which one is right.
- Conditions had the same problem: `attribute_exists({db.Home})` now checks `Home`.

### Converters that inherit their interface are used

2.x ignored a converter that gets its interface from a base class. Remove it to save items as before.

```csharp
// NumberConverter<T> implements IReferenceTypeConverter<T>
public class MoneyConverter : NumberConverter<Money> { /* ... */ }

public class MyConverters : AttributeValueConverters
{
    // Before: 2.x saves an object with all members, 3.0.0 saves a number
    public MoneyConverter MoneyConverter { get; } = new();

    // After: remove it
}
```

A converter for a type that the library already supports, such as `string`, gives a build error instead: `'string' has several converters`. The fix is the same.

### Ignored properties that hide another are not saved

```csharp
// Before: 2.x saves Note anyway, 3.0.0 saves nothing
[DynamoDBIgnore]
public new string Note { get; set; }

// After: saves Note
public new string Note { get; set; }
```

If the inherited property has a name, such as `[DynamoDBProperty("n")]`, add it to `Note` too, because 2.x used it.

### Already saved wrong by 2.x

Check values that were read and saved again with these language settings:

| Language | 2.x read | As |
|---|---|---|
| Such as German | `-1.5` | `-15` |
| Such as Thai or Persian | `DateOnly` in 2026 | Another year, such as 1483 |

## 4. Check changed behavior

### UTC dates stay UTC

```mermaid
flowchart LR
    subgraph after["3.0.0"]
        a1["Saved<br>12:00Z"] --> a2["Read<br>12:00 UTC"] --> a3["Saved again<br>12:00Z"]
    end
    subgraph before["2.x"]
        b1["Saved<br>12:00Z"] --> b2["Read<br>14:00 local"] --> b3["Saved again<br>14:00+02:00"]
    end
```

```csharp
// Before: 2.x gives 14:00, 3.0.0 gives 12:00
order.Created.ToString("HH:mm")

// After: gives 14:00
order.Created.ToLocalTime().ToString("HH:mm")
```

- Correct keys that were saved with an offset, because DynamoDB compares the text. This includes servers in UTC, where 2.x saved `+00:00` instead of `Z`.
- Dates that were saved with an offset are still read as local time.
- Compare with `DateTime.UtcNow` instead of `DateTime.Now`.
- Dates in a local format, such as `03/04/2026` from another program, are always read with the month first. Correct them to ISO 8601.

### Enum numbers are no longer cut

This only affects enums saved as numbers. Those based on `int`, the default, are saved as before.

```mermaid
flowchart LR
    subgraph after["3.0.0"]
        a1["long enum<br>5000000000"] -->|save| a2["5000000000"]
        a3["Saved number 300"] -->|read as byte enum| a4["Throws"]
    end
    subgraph before["2.x"]
        b1["long enum<br>5000000000"] -->|save| b2["705032704"]
        b3["Saved number 300"] -->|read as byte enum| b4["44"]
    end
```

Reading a negative number for a `ulong` enum, such as `-1` that 2.x saved for `ulong.MaxValue`, also throws. Negative numbers for `uint` enums can still be read. Correct the saved items, or keep the 2.x behavior, which still cuts large values, with a converter for the enum.

<details>
<summary>Converter that keeps the 2.x behavior</summary>

```csharp
public class PermissionsConverter : IValueTypeConverter<Permissions>
{
    public Permissions? Read(AttributeValue value) =>
        int.TryParse(value.N, CultureInfo.InvariantCulture, out var number) ? unchecked((Permissions)number) : null;

    public AttributeValue Write(Permissions value) =>
        new() { N = unchecked((int)value).ToString(CultureInfo.InvariantCulture) };
}

public class MyConverters : AttributeValueConverters
{
    public PermissionsConverter PermissionsConverter { get; } = new();
}

[DynamoDbMarshallerOptions(Converters = typeof(MyConverters))]
```

</details>

### Sorted sets of strings no longer depend on the culture

2.x lost strings that are equal in the current culture, such as the two ways of writing `é`. The order is now `A B a b` instead of `a A b B`. Sort the values when you show them.

### Inherited interface members are included

2.x left out members that an interface inherits. Ignore those that should not be saved. If several have the same name, declare the one to use in the interface itself.

### Values that can't be read throw

2.x read the number `123` as `null` for a `string?`, and the next save removed it from the item. Correct the items, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that reads both types.

```csharp
public class PhoneConverter : IReferenceTypeConverter<string>
{
    public string? Read(AttributeValue value) => value.S ?? value.N;
    public AttributeValue Write(string value) => new() { S = value };
}

public class MyConverters : AttributeValueConverters
{
    public MyConverters() => StringConverter = new PhoneConverter(); // Used for all strings in the type
}
```

| Also affected | 2.x | 3.0.0 |
|---|---|---|
| Number that is too large for `float` | Infinity | Throws. Use `double` |
| Unreadable element of an `IEnumerable<T>` | Throws when enumerated | Throws from `Unmarshall` |
| Text with several characters for `char` | The first character | Throws. Use `string` |
| Value that a converter for a class reads as `null`, for a nullable member | `null` | Throws. Return a value, or save `NULL` instead |

### `NULL` is read as `null`

3.0.0 doesn't send `NULL` to a converter for a class when the member is nullable. Apply defaults after reading.

```csharp
// Before
public string? Read(AttributeValue value) => value.NULL is true ? "Unknown" : value.S;
var name = person.Name;

// After
public string? Read(AttributeValue value) => value.S;
var name = person.Name ?? "Unknown";
```

### `InitializeCollections` no longer hides values

This only affects you if you set `AWSConfigs.InitializeCollections = true`. It is off by default.

| Saved value for an object or a collection | 2.x | 3.0.0 |
|---|---|---|
| `NULL`, for a nullable member | Empty | `null` |
| `NULL`, for other members | Empty | Throws. Make the member nullable |
| Another type, such as text for a list | Empty | Throws. Correct the items, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) |

### Two values throw instead of being changed

| Value | 2.x | 3.0.0 |
|---|---|---|
| `char` that is half of a character, such as an emoji | Saved as `\uFFFD` | Throws. Use `string` |
| Index key with several attributes for one part | Only the first is used | Throws. Use a [query](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#query-an-index) |

### Requests that already failed in 2.x

These only affect you if you catch the error from DynamoDB.

| Request | 3.0.0 |
|---|---|
| Saves an empty set, or a set with `null` | Throws before the request. Make the set nullable, and use `null` instead |
| `SET {db.Email} = {arg.Email}` with `null` | Saves `NULL`, except in the key of an index. See [how to remove it instead](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#null) |
| `SET {db.Home.City} = {arg.Home.City}` with `null` as `Home` | Throws before the request. Check `Home` first, or update all of it |
| Saves `NaN`, infinity or a `double` that is too large or too small | Throws with the name of the member |

## 5. Deploy

1. Update applications that only read, because 2.x can't read large enum values from 3.0.0. For `ulong` enums, use the [converter](#enum-numbers-are-no-longer-cut) until 2.x no longer saves.
2. Update those that save.
3. Correct dates in keys last, because 2.x keeps saving them with an offset.
