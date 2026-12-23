DynamoDB.SourceGenerator writes the mapping code between your C# types and the low-level DynamoDB client at compile time. New here? Start with the [README](https://github.com/inputfalken/DynamoDB.SourceGenerator#readme).

```mermaid
flowchart LR
    a["Your type"] <-->|"Marshall<br>Unmarshall"| b["Item"] <--> c["DynamoDB client"]
```

| You want to | Go to |
|---|---|
| Write updates, conditions and queries | [Expressions](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions) |
| Create keys for tables and indexes | [Keys](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Keys) |
| See how types are stored | [Type mapping](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Type-mapping) |
| Store enums as names, or use several marshallers | [Configuration](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Configuration) |
| Support another type | [Custom converters](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters) |
| Switch from `DynamoDBContext` | [Move from DynamoDBContext](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Move-from-DynamoDBContext) |
| Upgrade from 2.x | [Migrate to 3.0.0](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Migrate-to-3.0.0) |

See also the [samples](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples) and [benchmarks](https://inputfalken.github.io/DynamoDB.SourceGenerator/).
