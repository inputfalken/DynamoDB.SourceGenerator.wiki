| .NET type | DynamoDB type |
|---|---|
| `string`, `char`, `Guid` | `S` |
| `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan` | `S` (ISO 8601) |
| Integers up to 64 bits, `decimal`, `double`, `float` | `N` |
| Enums | `N`, or `S` if you [store names](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Configuration#enums) |
| `bool` | `BOOL` |
| `MemoryStream` | `B` |
| Arrays, including `byte[]`, and `List<T>` with its interfaces | `L` |
| `HashSet<T>`, `SortedSet<T>`, `ISet<T>`, `IReadOnlySet<T>` | `SS` for `string`, `NS` for numbers |
| `Dictionary<string, T>` with its interfaces, `ILookup<string, T>` | `M` |
| Your own types and tuples | `M` |

Other .NET types, such as `Uri` and `Queue<T>`, and classes that inherit a .NET collection give a build error until you add a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters).

## Missing values

| Declaration | Missing when reading | `null` when writing |
|---|---|---|
| `string`, `int` | Throws | Throws |
| `string?`, `int?` | `null` | Left out of the item |
| `string` without [nullable reference types](https://learn.microsoft.com/dotnet/csharp/nullable-references) | `null` | Left out of the item |

DynamoDB does not allow empty sets or sets with `null`, so saving one throws. Use a nullable set with the value `null` instead.

## Your own types

`[DynamoDBMarshaller]` works on a top-level `public partial` class, record, struct or `record struct` that is not generic. Types used by its members need no attribute.

| Attribute on a member | Purpose |
|---|---|
| `[DynamoDBHashKey]`, `[DynamoDBRangeKey]` | Marks the [key](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Keys) |
| `[DynamoDBProperty("Contact")]` | Sets the name in the table |
| `[DynamoDBIgnore]` | Leaves the member out |

## Members and constructors

Every public property and field is saved, except those with `[DynamoDBIgnore]`. A property without a public `set` or `init` is only read back when the constructor sets it.

| Type | Created with |
|---|---|
| Record | Its primary constructor |
| Other types | An object initializer |
| Any type with `[DynamoDBMarshallerConstructor]` | That constructor |

```csharp
[DynamoDBMarshaller]
public partial class Account
{
    [DynamoDBMarshallerConstructor]
    public Account(string id, decimal balance)
    {
        Id = id; // Assign each parameter directly
        Balance = balance;
    }

    [DynamoDBHashKey]
    public string Id { get; }

    public decimal Balance { get; }
}
```

## Moving from `DynamoDBContext`

| Code | `DynamoDBContext` by default | This library |
|---|---|---|
| `bool` | `N` | `BOOL` |
| `byte[]` | `B` | `L` |
| Lists of strings or numbers | `SS`, `NS` | `L` |
| `Converter`, `StoreAsEpoch` | Used | Build error |
| `[DynamoDBVersion]` | Checks the version | Only sets the name |

To read existing items, add [custom converters](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters).
