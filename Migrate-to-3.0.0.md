Most projects only need step 1 and a new build.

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

**`EnumConversion.Integer` is renamed**

```diff
- [DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Integer)]
+ [DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Number)]
```

**`Converter`, `StoreAsEpoch` and `StoreAsEpochLong` are errors**, also as arguments next to a name, such as `[DynamoDBHashKey("PK"), DynamoDBProperty(typeof(MyConverter))]`. 2.x ignored them, so items are saved as before without them.

```diff
- [DynamoDBProperty(StoreAsEpoch = true)]
  public DateTime Created { get; set; }
```

**Types that lost their value are errors**, such as `object`, `Version` and classes that inherit `List<T>`. Ignore the member, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that also handles items saved by 2.x.

```diff
+ [DynamoDBIgnore]
  public object? Extra { get; set; }
```

**Members that share an attribute name are errors**, because 2.x only saved one of them: the last one, or the inherited one. Ignore the others, or give them their own name and make them nullable, because saved items don't have them.

```diff
- [DynamoDBProperty("Name")]
- public string First { get; set; }
+ [DynamoDBProperty("FirstName")]
+ public string? First { get; set; }

  public string Name { get; set; }
```

**Optional constructor parameters that aren't used for their read-only member are errors**, because 2.x replaced the saved value with the default. Assign the parameter directly and mark the constructor, or ignore the member.

```diff
  public required string Id { get; set; }
  public int Count { get; }

- public Account(int count = 1) => Count = Math.Abs(count);
+ [DynamoDBMarshallerConstructor]
+ public Account(int count = 1) => Count = count;
```

The build doesn't report parameters with another name than the member, so mark those constructors too.

**`[DynamoDBMarshaller]` needs a public type** that is neither nested nor generic.

```diff
- internal partial record Person(string Id);
+ public partial record Person(string Id);
```

**A list as `ArgumentType` is one value**, so `arg.Count` is gone. The same goes for `arg.Value` of a nullable value.

```diff
- [DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof(List<string>))]
+ [DynamoDBMarshaller(AccessName = "WithTags", ArgumentType = typeof((List<string> Tags, int Count)))]
```

## 3. Check changed behavior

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

- Call `ToLocalTime()` where you need local time.
- Correct keys that were saved with an offset, because DynamoDB compares the text.

### Enum numbers are no longer cut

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

Reading `-1`, which 2.x saved for `ulong.MaxValue`, also throws. Correct the saved items, or keep the 2.x behavior with a converter for the enum.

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

2.x read some of them as `null`, and the next save removed them from the item.

| Saved value | 2.x | 3.0.0 |
|---|---|---|
| Another type than a nullable member, such as a number for `string?` | `null` | Throws. Correct the items, or add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that reads both types |
| Text with several characters for `char` | The first character | Throws. Use `string` |
| Value that a converter for a class reads as `null`, for a nullable member | `null` | Throws. Return a value, or save `NULL` instead |
| `NULL` for a nullable member with a converter for a class | Sent to the converter | `null`. Apply defaults after reading |
| `NULL` for an object or a nullable collection, with the AWS setting `InitializeCollections = true` | Empty | `null`, or throws if the member isn't nullable |

With `InitializeCollections = true`, another type for an object or a collection is still read as empty.

### Sets and `null`

| Code | 2.x | 3.0.0 |
|---|---|---|
| Save an empty set, or a set with `null` | DynamoDB rejects it | Throws. Use a nullable set with the value `null` |
| `SET {db.Email} = {arg.Email}` with `null` | DynamoDB rejects it | Saves `NULL`. Use `REMOVE` to remove the attribute |
| `SET {db.Home.City} = {arg.Home.City}` when `Home` is `null` | DynamoDB rejects it | Throws. Check your own object for `null` first, or make `Home` nullable and update all of it |

## 4. Check saved items

> [!IMPORTANT]
> 2.x can't read large enum values from 3.0.0. Update applications that only read before those that save.
>
> Renamed attributes, and values from converters that 2.x ignored, can't be read by the other version. Correct the items before 3.0.0 saves them, because old names of nullable members are read as `null`. To avoid this, keep the old name or format as described below.

| Code | 2.x | 3.0.0 | What to do |
|---|---|---|---|
| `[DynamoDBProperty(AttributeName = "x")] string Name` | Saved as `Name` | Saved as `x` | Rename the attribute in the items, or remove the name. For a key, remove the name |
| `[DynamoDBVersion("x")] int? Version` | Saved as `Version` | Saved as `x` | Same as above |
| `SET {db.Home} = {arg.Home}` of type `Address` | Saved as `Address` | Saved as `Home` | Move the value in the items |
| `[DynamoDBProperty("a\\tb")]` | Saved with a tab | Saved as `a\tb` | Rename the attribute in the items, or use `"a\tb"` |
| Custom converter that inherits `IValueTypeConverter<T>` or `IReferenceTypeConverter<T>` from a base class | Ignored | Used | Correct the items, or remove the converter. Also remove it if the build reports several for one type |
| Property hidden by one with `[DynamoDBIgnore]` | Saved | Not saved | Remove `[DynamoDBIgnore]` to keep it |
| `-1.5` read with language settings such as German | `-15` | `-1.5` | Check numbers that were read and saved again |
