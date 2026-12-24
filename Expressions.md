`ToAttributeExpression`, from the namespace `DynamoDBGenerator.Extensions`, turns your types into expressions for updates, conditions and queries.

```mermaid
flowchart LR
    db["db<br>names in the table"] --> l["(db, arg) =><br>$'SET {db.Status} = {arg.Status}'"]
    arg["arg<br>your values"] --> l
    l --> e["Expressions<br>SET #Status = :p1"]
    l --> n["Names<br>#Status = Status"]
    l --> v["Values<br>:p1 = 3"]
```

The examples use this type. `AccessName` is a name you choose, and `ArgumentType` holds the values for one kind of request:

```csharp
[DynamoDBMarshaller]
[DynamoDBMarshaller(AccessName = "Ship", ArgumentType = typeof((OrderStatus Status, OrderStatus Expected)))]
[DynamoDBMarshaller(AccessName = "FindByCustomer", ArgumentType = typeof((string CustomerId, DateTime From)))]
public partial record Order(
    [property: DynamoDBHashKey] string Id,
    [property: DynamoDBGlobalSecondaryIndexHashKey("ByCustomer")] string CustomerId,
    [property: DynamoDBGlobalSecondaryIndexRangeKey("ByCustomer")] DateTime Created,
    OrderStatus Status,
    Address Address,
    string? Note
);

public record Address(string Street, string City);

public enum OrderStatus { New = 1, Paid = 2, Shipped = 3 }
```

## Update with a condition

Pass one lambda per expression:

```csharp
var ship = Order.Ship.ToAttributeExpression(
    (OrderStatus.Shipped, OrderStatus.Paid),
    (db, arg) => $"SET {db.Status} = {arg.Status}", // SET #Status = :p1
    (db, arg) => $"{db.Status} = {arg.Expected}"    // #Status = :p2
);

await client.UpdateItemAsync(new UpdateItemRequest
{
    TableName = "Orders",
    Key = Order.OrderMarshaller.PrimaryKeyMarshaller.PartitionKey("1"),
    UpdateExpression = ship.Expressions[0],
    ConditionExpression = ship.Expressions[1],
    ExpressionAttributeNames = ship.Names,
    ExpressionAttributeValues = ship.Values
});
```

## Query an index

```csharp
var query = Order.FindByCustomer.ToAttributeExpression(
    ("c1", new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc)),
    (db, arg) => $"{db.CustomerId} = {arg.CustomerId} AND {db.Created} >= {arg.From}"
); // #CustomerId = :p1 AND #Created >= :p2

var response = await client.QueryAsync(new QueryRequest
{
    TableName = "Orders",
    IndexName = "ByCustomer",
    KeyConditionExpression = query.Expressions[0],
    ExpressionAttributeNames = query.Names,
    ExpressionAttributeValues = query.Values
});

var orders = response.Items.Select(Order.OrderMarshaller.Unmarshall);
```

## Good to know

| Expression | Result |
|---|---|
| `{db.Address.City}` | `#Address.#City` |
| `SET {db.Note} = {arg}` with `ArgumentType = typeof(string)` | `SET #Note = :p1` |
| `SET {db.Note} = {arg.Note}` with `null` | Saves `NULL`. The member must be nullable |
| `{arg.Address.City}` when `Address` is `null` | Throws. Check your own object for `null` first, not `arg`, or make `Address` nullable and update all of it |
| `{db.Note} = {arg.Note}` with `null` in a condition | Matches a saved `NULL`, but not a missing attribute, which is how `null` members are saved. Use `attribute_not_exists` |
| `REMOVE {db.Note}` | Removes the attribute. Needed for keys of an index, which can't be `NULL` |
| `attribute_not_exists({db.Note})` | Checks that the attribute is missing |

> [!WARNING]
> When no expression uses a value, leave out `ExpressionAttributeValues`, because DynamoDB rejects an empty one. The same goes for `ExpressionAttributeNames` when no expression uses a name.
