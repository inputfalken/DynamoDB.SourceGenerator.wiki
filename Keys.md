Attributes from the AWS SDK describe the keys, and the marshaller creates them.

```mermaid
flowchart LR
    a["[DynamoDBHashKey]<br>[DynamoDBRangeKey]"] --> p["PrimaryKeyMarshaller"]
    b["[DynamoDBGlobalSecondaryIndexHashKey]<br>[DynamoDBGlobalSecondaryIndexRangeKey]<br>[DynamoDBLocalSecondaryIndexRangeKey]"] --> i["IndexKeyMarshaller(name)"]
    p --> k["PartitionKey(pk)<br>RangeKey(rk)<br>Keys(pk, rk)"]
    i --> k
```

With the `Order` type from [Expressions](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions):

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
| `IndexKeyMarshaller("Unknown")` | No index has that name |

[Complete sample](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples/KeyConversion)
