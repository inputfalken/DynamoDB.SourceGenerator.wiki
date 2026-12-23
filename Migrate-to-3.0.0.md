This guide is for projects that move from 2.x to 3.0.0. Most projects only need [.NET 10](#1-update-the-project) and a new build. Items are saved and read as before, except in the cases below.

1. [Update the project](#1-update-the-project)
2. [Fix build errors](#2-fix-build-errors)
3. [Check changed behavior](#3-check-changed-behavior)
4. [Check saved items](#4-check-saved-items) before you deploy

## 1. Update the project

Version 3.0.0 requires .NET 10. Projects on .NET 8 or 9 should keep **both** packages on 2.x until they are upgraded.

```shell
dotnet add package DynamoDBGenerator --version 3.0.0
dotnet add package DynamoDBGenerator.SourceGenerator --version 3.0.0
```

If the project references `AWSSDK.DynamoDBv2` directly, update it to 4.1.100.1 or later.

## 2. Fix build errors

A type that can't be generated now gives the error `DYNAMODBGEN001`, which names the type and the problem. Before, you could get only a warning, or lose values without knowing.

| Error | What to do |
|---|---|
| `EnumConversion.Integer` does not exist | Use `EnumConversion.Number` |
| `Converter`, `StoreAsEpoch` or `StoreAsEpochLong` is not supported | Remove the setting. Version 2.x never used it, so saved items are not affected. Only add a [custom converter][converters] if something else, such as `DynamoDBContext`, saves items in that format |
| A type is not supported, add a custom converter | See [unsupported types](#unsupported-types) |
| Only public types that are neither nested nor generic are supported | Move the type with `[DynamoDBMarshaller]` to the top level, make it `public` and remove its type parameters |
| `arg.Count` does not exist, or `arg.Value` for a nullable value such as `int?` | Use `arg` for the value itself. Pass anything else, such as the count, as a value of its own, for example in a tuple |

### Unsupported types

This affects .NET types such as `object`, `Version` and `JsonElement`, and classes that inherit a .NET collection. Their value was lost when it was saved or read. Choose one:

- **Add a [custom converter][converters]** to save the value. Items saved by 2.x don't have the new format, so make the member nullable or handle the old format in the converter.
- **Add `[DynamoDBIgnore]`** to leave the member out. A record parameter then needs a default value, such as `[property: DynamoDBIgnore] object? Extra = null`.

## 3. Check changed behavior

| Change | Who is affected | What to do |
|---|---|---|
| A `DateTime` saved as UTC is read as UTC, and stays UTC when it is saved again. Before, it became local time and was saved with an offset such as `+02:00` | Code that expects local time. Keys and conditions with dates that were read from an item, because DynamoDB compares the text | Call `ToLocalTime()` where you need local time. Correct keys that 2.x saved with an offset |
| Saving an empty set, or a set with `null`, throws a `DynamoDBMarshallingException` | Code that handles the error from DynamoDB, which doesn't allow such sets | Make the set nullable and use `null` instead of an empty set |
| `null` in an expression is sent as `NULL`. Before, DynamoDB rejected the request | Code that relied on the error | Use `REMOVE` to remove an attribute |
| Reading an enum number that doesn't fit the type of the enum throws. Before, it became another value | Items with invalid enum numbers, and [large values of `ulong` enums](#large-enum-values) | Correct the items |
| Numbers and dates no longer depend on the language settings of the machine | Applications that run with settings such as German | See [language settings](#language-settings) |

## 4. Check saved items

You can skip the headings that don't apply to you.

> [!IMPORTANT]
> For large enum values and attribute names, 2.x can't read what 3.0.0 saves. Update every application that reads the items before those that save them.

### Large enum values

*Affects enums based on `long`, `uint` or `ulong`, stored as numbers, with values that don't fit in an `int`.*

These values were cut to 32 bits. Now the real number is saved.

| Enum based on | Items saved by 2.x |
|---|---|
| `uint` | Still read correctly |
| `long` | Large values were already lost, and are read as another value |
| `ulong` | Most large values were already lost. Negative numbers, such as `-1` for `ulong.MaxValue`, worked in 2.x but now throw |

Keys and conditions with large values no longer match the old numbers. Correct the saved items, or keep the old numbers with a custom converter:

```csharp
using System.Globalization;
using Amazon.DynamoDBv2.Model;
using DynamoDBGenerator.Converters;
using DynamoDBGenerator.Options;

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
```

Then add `[DynamoDbMarshallerOptions(Converters = typeof(MyConverters))]` to the type with `[DynamoDBMarshaller]`. The converter still cuts large values, so only use it when existing items or keys depend on the old numbers.

### Attribute names that were ignored

*Affects members with `[DynamoDBProperty(AttributeName = "x")]`, or with a name in another attribute, such as `[DynamoDBVersion("x")]`.*

The name was ignored, and the member was saved under its own name. Now the name is used. Rename the attribute in the saved items, or remove the name from the code to keep the old one.

### Whole nested objects in expressions

*Affects expressions that use a whole object, such as `SET {db.Home} = {arg.Home}` or `REMOVE {db.Home}`, when the attribute has another name than its type.*

The expression used an attribute named after the type, such as `Address` instead of `Home`. Now it uses the right one. Move the value in the saved items. If separate updates set several members of the same type, only the last one was kept.

### Hidden properties

*Affects properties with `[DynamoDBIgnore]` that hide another property with `new`.*

The hidden property is no longer saved.

### Language settings

*Affects applications that ran with settings where a point separates thousands, such as German, Danish, Spanish, Italian or Dutch.*

Decimal numbers were read wrong, for example `-1.5` as `-15`. If the application saved such an item again, the wrong value was saved too. Check items with `decimal`, `double` and `float` values. With settings such as Swedish or French, reading them failed instead.

## Problems?

[Open an issue](https://github.com/inputfalken/DynamoDB.SourceGenerator/issues) with the error and the type it names.

[converters]: https://github.com/inputfalken/DynamoDB.SourceGenerator#custom-converters
