## Several marshallers for one type

Each `[DynamoDBMarshaller]` generates a static property:

```csharp
// Person.PersonMarshaller
[DynamoDBMarshaller]
// Person.WithEmail
[DynamoDBMarshaller(AccessName = "WithEmail", ArgumentType = typeof(string))]
public partial record Person([property: DynamoDBHashKey] string Id, string Email);
```

| Option | Purpose | Default |
|---|---|---|
| `AccessName` | Name of the property | `EntityType` + `Marshaller` |
| `ArgumentType` | Type of the values for your [expressions](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions), often a named tuple | `EntityType` |
| `EntityType` | Type to save and load, when it is not the type with the attribute | The type with the attribute |

## A type you can't change

```csharp
[DynamoDBMarshaller(EntityType = typeof(Contract), AccessName = "ContractMarshaller")]
public static partial class Marshallers;

var item = Marshallers.ContractMarshaller.Marshall(contract);
```

## Enums

`[DynamoDbMarshallerOptions]` on a class, record or struct applies to all its marshallers:

```csharp
[DynamoDbMarshallerOptions(EnumConversion = EnumConversion.Name)]
[DynamoDBMarshaller]
public partial record Order([property: DynamoDBHashKey] string Id, OrderStatus Status);
```

| `EnumConversion` | `OrderStatus.Paid` is saved as | Ignores case when reading |
|---|---|---|
| `Number` (default) | `2` | |
| `Name` | `"Paid"` | No |
| `CaseInsensitiveName` | `"Paid"` | Yes |
| `LowerCaseName` | `"paid"` | Yes |
| `UpperCaseName` | `"PAID"` | Yes |

`Number` and the name options can't read each other's values, so convert saved items before you switch. A number that doesn't fit the type of the enum throws.

[Complete sample](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples/Configuration)
