A converter supports another type, or changes how a type is saved.

```mermaid
flowchart LR
    a["Uri"] <-->|"UriConverter"| b["S (string)"]
```

## Support another type

```csharp
public class UriConverter : IReferenceTypeConverter<Uri> // IValueTypeConverter<T> for structs and enums
{
    // Return null when the value can't be read
    public Uri? Read(AttributeValue value) =>
        Uri.TryCreate(value.S, UriKind.Absolute, out var uri) ? uri : null;

    public AttributeValue Write(Uri value) => new() { S = value.AbsoluteUri };
}

public class MyConverters : AttributeValueConverters
{
    public UriConverter UriConverter { get; } = new();
}

[DynamoDbMarshallerOptions(Converters = typeof(MyConverters))]
[DynamoDBMarshaller]
public partial record Link([property: DynamoDBHashKey] string Id, Uri Target);
```

- Inherit from `AttributeValueConverters` to keep the default converters. Otherwise `string`, `int` and other basic types give a build error.
- The same converter instance is used for every value, so it must be thread-safe.
- Returning `null` from `Read` throws, also for nullable members.
- `Read` is not called for missing values, or for `NULL` when the member is nullable. Nullable members are then `null`, and others throw.
- A converter can inherit its interface from a base class.
- A converter class handles one type. Use one class for each type.
- The property or field with the converter must be an instance member that can be read.

## Replace a default

Assign the inherited property. This saves every `DateTime` in the type as a Unix timestamp:

```csharp
public class EpochConverter : IValueTypeConverter<DateTime>
{
    public DateTime? Read(AttributeValue value) =>
        long.TryParse(value.N, out var seconds)
            ? DateTimeOffset.FromUnixTimeSeconds(seconds).UtcDateTime
            : null;

    // A DateTime without a kind is treated as local time, so prefer UTC
    public AttributeValue Write(DateTime value) =>
        new() { N = new DateTimeOffset(value).ToUnixTimeSeconds().ToString(CultureInfo.InvariantCulture) };
}

public class EpochConverters : AttributeValueConverters
{
    public EpochConverters() => DateTimeConverter = new EpochConverter();
}
```

> [!NOTE]
> Sets of strings and numbers don't use replaced converters. To change how they are saved, add a converter for the whole set, such as `IReferenceTypeConverter<HashSet<double>>`.

To change only one member, give it a type of its own, such as `public readonly record struct Epoch(DateTime Value);`, and add an `IValueTypeConverter<Epoch>`.

## Derived types

A converter for the base type can save which type the value has. Without one, an abstract type gives a build error, and members of a derived type are not saved.

```mermaid
flowchart LR
    a["Circle"] --> s["ShapeConverter"]
    b["Square"] --> s
    s <--> m["M (map)<br>$type = circle<br>Radius = 2"]
```

<details>
<summary>Converter for derived types</summary>

```csharp
public abstract record Shape;

[DynamoDBMarshaller]
public partial record Circle(double Radius) : Shape;

[DynamoDBMarshaller]
public partial record Square(double Side) : Shape;

public class ShapeConverter : IReferenceTypeConverter<Shape>
{
    public Shape? Read(AttributeValue value) => value.M?.GetValueOrDefault("$type")?.S switch
    {
        "circle" => Circle.CircleMarshaller.Unmarshall(value.M),
        "square" => Square.SquareMarshaller.Unmarshall(value.M),
        _ => null
    };

    public AttributeValue Write(Shape value) => value switch
    {
        Circle x => WithType("circle", Circle.CircleMarshaller.Marshall(x)),
        Square x => WithType("square", Square.SquareMarshaller.Marshall(x)),
        _ => throw new InvalidOperationException($"Unknown shape '{value.GetType()}'")
    };

    private static AttributeValue WithType(string type, Dictionary<string, AttributeValue> members) =>
        new() { M = new(members) { ["$type"] = new() { S = type } } };
}

public class ShapeConverters : AttributeValueConverters
{
    public ShapeConverter ShapeConverter { get; } = new();
}

[DynamoDbMarshallerOptions(Converters = typeof(ShapeConverters))]
[DynamoDBMarshaller]
public partial record Drawing([property: DynamoDBHashKey] string Id, Shape Shape);
```

</details>

## Converters with dependencies

If your class with converters has constructor parameters, the marshaller becomes a method that you pass an instance to. The same happens when the class is abstract, or has a private constructor or a `required` member. Call the method once and keep the result:

```csharp
var marshaller = Link.LinkMarshaller(new Link.MarshallerOptions(new MyConverters(dependency)));
```

If your type already has a member named `MarshallerOptions`, use `GeneratedMarshallerOptions`. Other generated names that are taken get the same prefix, such as `GeneratedLinkMarshaller`.
