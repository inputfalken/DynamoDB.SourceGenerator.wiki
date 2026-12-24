| .NET type | DynamoDB type |
|---|---|
| `string`, `char`, `Guid` | `S` (string) |
| `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan` | `S` (string, ISO 8601) |
| Integers up to 64 bits, `decimal`, `double`, `float` | `N` (number) |
| Enums | `N`, or `S` if you [store names](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Configuration#enums) |
| `bool` | `BOOL` (boolean) |
| `MemoryStream` | `B` (binary) |
| Arrays, including `byte[]`, and `List<T>` with its interfaces | `L` (list) |
| `HashSet<T>`, `SortedSet<T>`, `ISet<T>`, `IReadOnlySet<T>` of strings or numbers | `SS` (string set) or `NS` (number set) |
| `Dictionary<string, T>` with its interfaces, `ILookup<string, T>` | `M` (map) |
| Your own types and tuples | `M` (map) |

Other .NET types, such as `Uri` and `Queue<T>`, and classes that inherit a .NET collection give a build error until you add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters).

> [!TIP]
> Use UTC for a `DateTime` in keys and queries. It is saved with its own offset, and DynamoDB compares dates as text. For the same reason, `DateTimeOffset` with different offsets and `TimeSpan` don't sort correctly.

> [!WARNING]
> `NaN`, infinity and `double` values outside [the range of DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html#limits-data-types-numbers) throw when they are saved. So does a `char` that is only half of a character, such as an emoji. Use a `string` for those.

## Missing values

| Declaration | Missing when reading | `null` when writing |
|---|---|---|
| `string`, `int` | Throws | Throws |
| `string?`, `int?` | `null` | Left out of the item |
| `string` without [nullable reference types](https://learn.microsoft.com/dotnet/csharp/nullable-references) | `null` | Left out of the item |

Initializers such as `= [];` don't replace missing values. A saved `NULL` is read like a missing value, unless the member can't be null and has a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) that reads it. A value that can't be converted throws, also for nullable members. Examples are a number for `string?` and text with several characters for `char`.

> [!WARNING]
> Saving an empty set, or a set with `null`, throws, because DynamoDB does not allow them. Use a nullable set with the value `null` instead.

## Your own types

`[DynamoDBMarshaller]` works on a top-level `public partial` class, record, struct or `record struct` that is not generic. Types used by its members need no attribute.

| Attribute on a member | Purpose |
|---|---|
| `[DynamoDBHashKey]`, `[DynamoDBRangeKey]` | Marks the [key](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Keys) |
| `[DynamoDBProperty("Contact")]` | Sets the name in the table |
| `[DynamoDBIgnore]` | Leaves the member out |

Names can contain any character. Every saved member needs its own, also when it is computed, and the build reports members that share one. Only types that are used solely as `ArgumentType` can share names.

## Members and constructors

Every public property and field is saved, also computed ones, except those with `[DynamoDBIgnore]`. A property without a public `set` or `init` is only read back when the constructor sets it.

| Type | Created with |
|---|---|
| Record | Its primary constructor. Members that it does not store are set afterwards |
| Record from another project | An object initializer if that is enough, otherwise its primary constructor, unless a read-only property needs another one. That constructor must assign its parameters unchanged, because the build can't check it |
| Other types | An object initializer |
| Any type in the same project with `[DynamoDBMarshallerConstructor]` | That constructor. Use `[method: DynamoDBMarshallerConstructor]` for the primary constructor of a record |

```csharp
[DynamoDBMarshaller]
public partial class Account
{
    [DynamoDBMarshallerConstructor]
    public Account(string id, decimal balance)
    {
        Id = id; // Assign each parameter directly. A fallback such as id ?? "x" also works
        Balance = balance;
    }

    [DynamoDBHashKey]
    public string Id { get; }

    public decimal Balance { get; }
}
```
