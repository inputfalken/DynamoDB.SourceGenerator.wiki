A clean build is not enough, because some changes only show in your items:

| You use | Effect | Step |
|---|---|---|
| `AttributeName = "..."`, `[DynamoDBVersion("...")]` or `\\` in a name | **Can lose data:** saved under another name | [3](#3-check-saved-items) |
| A converter that inherits its interface, or `[DynamoDBIgnore]` on a property that hides another | **Can lose data:** saved in another way, or not at all | [3](#3-check-saved-items) |
| `SET {db.Home}` where `Home` is your own type | Saved under another name | [3](#3-check-saved-items) |
| `DateTime` in UTC | Saved text changes, which matters in keys | [4](#utc-dates-stay-utc) |
| Enums based on `long`, `ulong` or `uint` | Large values are saved as another number | [4](#enum-numbers-are-no-longer-cut) |
| Items with values of another type than the member | Throws instead of reading `null` or an empty collection | [4](#values-that-cant-be-read-throw) |

```mermaid
flowchart TD
    build["1-2. Update and build"] --> items{"3. Saved items affected?"}
    items -->|No| behavior["4. Check changed behavior"]
    items -->|Yes| fix["Keep the old format<br>or correct the items"] --> behavior
    behavior --> deploy["5. Deploy, readers first"]
```

## 1. Update the project

```diff
- <TargetFramework>net8.0</TargetFramework>
+ <TargetFramework>net10.0</TargetFramework>

- <PackageReference Include="DynamoDBGenerator" Version="2.1.6" />
- <PackageReference Include="DynamoDBGenerator.SourceGenerator" Version="2.1.6" />
+ <PackageReference Include="DynamoDBGenerator" Version="3.0.0" />
+ <PackageReference Include="DynamoDBGenerator.SourceGenerator" Version="3.0.0" />
```

- On .NET 8 or 9, keep **both** packages on 2.x.
- If you reference `AWSSDK.DynamoDBv2` directly, use 4.1.100.1 or later.
- In a library, add `PrivateAssets="all"` to the reference to `DynamoDBGenerator.SourceGenerator`. Otherwise projects that use the library also get the generator.

## 2. Fix build errors

### Renamed enum option, and public types only

> 'EnumConversion' does not contain a definition for 'Integer'

> Only public types that are neither nested nor generic are supported

```csharp
// Before
[DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Integer)]
[DynamoDBMarshaller]
internal partial record Order(string Id, DayOfWeek Day);

// After
[DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Number)]
[DynamoDBMarshaller]
public partial record Order(string Id, DayOfWeek Day);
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

> [!WARNING]
> The build doesn't report parameters that are passed on with `this(...)` or `base(...)`. Mark a constructor that assigns the member directly.

### A list as `ArgumentType` is one value

`arg` is now the whole list, so `arg.Count` is gone. The same goes for `arg.Value` of a nullable value. Send the count as a value of its own.

```csharp
// Before
[DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof(List<string>))]

// After
[DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof((List<string> Tags, int Count)))]
```

## 3. Check saved items

These changes build without errors. The samples keep your items as they are, so 2.x and 3.0.0 can run at the same time.

> [!IMPORTANT]
> If you change the items instead, stop 2.x, correct them and then start 3.0.0. If you skip this, nullable members are read as `null`, and the next save of the whole item removes the old value.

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

2.x used the name of the type for members of your own types. The code stays the same, but move the value from `Address` to `Home` in items that were updated like this.

```csharp
public Address Home { get; set; }

(db, arg) => $"SET {db.Home} = {arg.Home}" // 2.x sets "Address", 3.0.0 sets "Home"
```

### Converters that inherit their interface are used

2.x ignored a converter that gets its interface from a base class. Remove it to save items as before.

```csharp
public class MoneyConverter : NumberConverter<Money> { /* ... */ } // NumberConverter implements IReferenceTypeConverter<T>

public class MyConverters : AttributeValueConverters
{
    // Before: 2.x saves { "M": { "Amount": { "N": "5" } } }, 3.0.0 saves { "N": "5" }
    public MoneyConverter MoneyConverter { get; } = new();

    // After: remove it
}
```

A converter for a type that the library already supports, such as `string`, gives a build error instead: `'string' has several converters`. The fix is the same.

### Ignored properties that hide another are not saved

```csharp
// Before: 2.x saves the inherited Note, 3.0.0 saves nothing
[DynamoDBIgnore]
public new string Note { get; set; }

// After: saves Note
public new string Note { get; set; }
```

### Already saved wrong by 2.x

With language settings such as German, 2.x read `-1.5` as `-15`. Check numbers that were read and saved again.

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

Reading `-1`, which 2.x saved for `ulong.MaxValue`, also throws. Negative numbers for `uint` enums can still be read. Correct the saved items, or keep the 2.x behavior, which still cuts large values, with a converter for the enum.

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

### Values that can't be read throw

2.x read the number `123` as `null` for a `string?`, and the next save removed it from the item. Correct the items, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that reads both types.

```csharp
public class PhoneConverter : IReferenceTypeConverter<string>
{
    public string? Read(AttributeValue value) => value.S ?? value.N;
    public AttributeValue Write(string value) => new() { S = value };
}
```

| Also affected | 2.x | 3.0.0 |
|---|---|---|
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

### Empty sets throw

DynamoDB doesn't allow empty sets, or sets with `null`, and rejected them in 2.x too. Use `null` instead of an empty set.

```csharp
// Before
public HashSet<string> Tags { get; set; }
post.Tags = tags;

// After
public HashSet<string>? Tags { get; set; }
post.Tags = tags.Count > 0 ? tags : null;
```

### `null` in an update saves `NULL`

DynamoDB rejected this in 2.x. Use `REMOVE` to remove the attribute.

```csharp
// Before: 3.0.0 saves NULL when Email is null
(db, arg) => $"SET {db.Email} = {arg.Email}"

// After: removes the attribute
(db, arg) => $"REMOVE {db.Email}"
```

`SET {db.Home.City} = {arg.Home.City}` now throws when a nullable `Home` is `null`. DynamoDB rejected it in 2.x. Check `Home` for `null` first, or update all of it.

## 5. Deploy

Update applications that only read before those that save, because 2.x can't read large enum values from 3.0.0.
