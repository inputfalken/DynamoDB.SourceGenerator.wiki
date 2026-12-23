DynamoDB.SourceGenerator writes the mapping code between your C# types and the low-level DynamoDB client at compile time. New here? Start with the [README](https://github.com/inputfalken/DynamoDB.SourceGenerator#readme).

```mermaid
flowchart TD
    type["Your type"] <--> items["Items"]
    type --> keys["Keys"]
    type --> expressions["Expressions"]
    items <--> client["DynamoDB client"]
    keys --> client
    expressions --> client
```

> [!NOTE]
> These pages describe 3.0.0. For 2.x, see the [README of 2.1.6](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/v2.1.6#readme).

## Guides

- **[Expressions](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions)**: write updates, conditions and queries
- **[Keys](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Keys)**: create keys for tables and indexes

## Reference

- **[Type mapping](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Type-mapping)**: how types are stored, missing values and constructors
- **[Configuration](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Configuration)**: several marshallers for one type, and enums as names
- **[Custom converters](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters)**: support another type, or change how one is stored

## Switch or upgrade

- **[Move from DynamoDBContext](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Move-from-DynamoDBContext)**: what changes in your code and data
- **[Migrate to 3.0.0](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Migrate-to-3.0.0)**: what changed since 2.x

See also the [samples](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples) and [benchmarks](https://inputfalken.github.io/DynamoDB.SourceGenerator/).
