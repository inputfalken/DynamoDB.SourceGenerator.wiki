Attributes from the AWS SDK describe the keys, and the marshaller creates them. The **partition key** is also called hash key, and the **sort key** is also called range key.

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
| Index key | Continue a query on an index after a certain item, together with its primary key. To read everything, use [Read all pages](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#read-all-pages) instead |

To continue after an item, combine its primary key and its index key:

```csharp
request.ExclusiveStartKey = new([
    .. Order.OrderMarshaller.PrimaryKeyMarshaller.PartitionKey("1"),
    .. Order.OrderMarshaller.IndexKeyMarshaller("ByCustomer").Keys("c1", created)
]);
```

Each attribute can only be added once. A local secondary index has the same partition key as the table, so combine `PrimaryKeyMarshaller.Keys(pk, rk)` with only `RangeKey(rk)` of the index.

To read from an index, or its next page, see [Query an index](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#query-an-index).

The methods accept any type, so these build but throw when the code runs. So does `null`:

| Code | Why |
|---|---|
| `PartitionKey(1)` | The key is a `string` |
| `Keys("1", "x")` | The table has no range key |
| `IndexKeyMarshaller("Unknown").PartitionKey("c1")` | No index has that name |
| Any key of a type without `[DynamoDBHashKey]` | Index keys need it too |
| `IndexKeyMarshaller("ByRegion").PartitionKey("eu")` when that part of the key has [several attributes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html#GSI.MultiAttributeKeys) | One value is not enough. Use a [query](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Expressions#query-an-index) with all of them, such as `{db.Region} = {arg.Region} AND {db.City} = {arg.City}` |

## What can be a key

A key is stored as a [string, number or binary](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_KeySchemaElement.html), so `bool`, collections and your own types can't be keys without a [custom converter](https://github.com/inputfalken/DynamoDB.SourceGenerator/wiki/Custom-converters). For a binary key, use `MemoryStream` and not `byte[]`, which is saved as a list.

The build reports keys that no table can have:

- Several partition keys or several sort keys for the table.
- The same member as both keys of the table or of an index.
- More than [four partition keys or four sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html#GSI.MultiAttributeKeys) in an index.
- Several sort keys in the same local secondary index, or a local and a global index with the same name.
- Index names that are missing or [not valid](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html#limits-naming-rules-tables-secondary-indexes).

A table with a [local secondary index](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html) must have a sort key. The build doesn't report a type without one, because your type may leave out some of the table's attributes.

[Complete sample](https://github.com/inputfalken/DynamoDB.SourceGenerator/tree/main/samples/KeyConversion)
