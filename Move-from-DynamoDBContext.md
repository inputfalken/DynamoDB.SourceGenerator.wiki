Both use the same attributes, but some values are stored in another way:

| Code | `DynamoDBContext` by default | This library |
|---|---|---|
| `bool` | `N` | `BOOL` |
| `byte[]` | `B` | `L` |
| Lists of strings or numbers | `SS`, `NS` | `L` |
| `Converter`, `StoreAsEpoch` | Used | Build error |
| `[DynamoDBVersion]` | Checks the version | Only sets the name |

> [!WARNING]
> Reading values that are stored in another way throws until you add [custom converters](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters).
