Attributes from the AWS SDK describe the keys, and the marshaller creates them.

```mermaid
flowchart TD
    a["[DynamoDBHashKey]<br>[DynamoDBRangeKey]"] --> p["PrimaryKeyMarshaller"]
    b["[DynamoDBGlobalSecondaryIndexHashKey]<br>[DynamoDBGlobalSecondaryIndexRangeKey]<br>[DynamoDBLocalSecondaryIndexRangeKey]"] --> i["IndexKeyMarshaller"]
```

Both have `PartitionKey(pk)`, `RangeKey(rk)` and `Keys(pk, rk)`:

```csharp
[DynamoDBMarshaller]
public partial record Order(
    [property: DynamoDBHashKey] string Id,
    [property: DynamoDBGlobalSecondaryIndexHashKey("ByCustomer")] string CustomerId,
    [property: DynamoDBGlobalSecondaryIndexRangeKey("ByCustomer")] DateTime Created
);
```

```csharp
var key = Order.OrderMarshaller.PrimaryKeyMarshaller.PartitionKey("1");
// { "Id": { "S": "1" } }

var index = Order.OrderMarshaller.IndexKeyMarshaller("ByCustomer").Keys("c1", created);
// { "CustomerId": { "S": "c1" }, "Created": { "S": "2026-01-01T00:00:00.0000000Z" } }
```

These throw:

| Code | Why |
|---|---|
| `PartitionKey(1)` | The key is a `string` |
| `Keys("1", "x")` | The table has no range key |
| `IndexKeyMarshaller("Unknown").PartitionKey("c1")` | No index has that name |

[Complete sample](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples/KeyConversion)
