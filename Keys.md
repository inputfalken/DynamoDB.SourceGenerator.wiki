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

| Key | Use it to |
|---|---|
| Primary key | Get, update or delete an item. If the table has a sort key, use `Keys`, because DynamoDB rejects half a key |
| Index key | Start a query on an index after an item you choose, together with the primary key |

```csharp
// For a local secondary index, use RangeKey, because the primary key already has the partition key
request.ExclusiveStartKey = new([
    .. Order.OrderMarshaller.PrimaryKeyMarshaller.PartitionKey("1"),
    .. Order.OrderMarshaller.IndexKeyMarshaller("ByCustomer").Keys("c1", created)
]);
```

To read from an index, or its next page, see [Query an index](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#query-an-index).

These throw:

| Code | Why |
|---|---|
| `PartitionKey(1)` | The key is a `string` |
| `Keys("1", "x")` | The table has no range key |
| `IndexKeyMarshaller("Unknown").PartitionKey("c1")` | No index has that name |
| `IndexKeyMarshaller("ByRegion").PartitionKey("eu")` when that part of the key has [several attributes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html#GSI.MultiAttributeKeys) | One value is not enough. Use a [query](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#query-an-index) |

## What can be a key

A key is stored as a [string, number or binary](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_KeySchemaElement.html), so `bool`, collections and your own types can't be keys without a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters). That includes `byte[]`, which is saved as a list. Use `MemoryStream` for binary keys.

The build reports keys that no table can have:

- Several partition keys or several sort keys for the table.
- The same member as both keys of the table or of an index.
- More than [four partition keys or four sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html#GSI.MultiAttributeKeys) in an index.
- Several sort keys in the same local secondary index, or a local and a global index with the same name.
- Index names that are missing or [not valid](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html#limits-naming-rules-tables-secondary-indexes).

The build does not report a [local secondary index](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html) on a type without a sort key, because the type can be a part of the item. The table must have one.

[Complete sample](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples/KeyConversion)
