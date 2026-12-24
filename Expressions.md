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

Pass one lambda per expression, and use all of them in the same request, because DynamoDB rejects names and values that are not used:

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

var request = new QueryRequest
{
    TableName = "Orders",
    IndexName = "ByCustomer",
    KeyConditionExpression = query.Expressions[0],
    ExpressionAttributeNames = query.Names,
    ExpressionAttributeValues = query.Values
};

var response = await client.QueryAsync(request);
var orders = response.Items.Select(Order.OrderMarshaller.Unmarshall);
```

Filters and projections work the same way. If a request or an index only returns some attributes, read them with a type that only has those members.

### Read all pages

A response has at most [1 MB](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html). To read everything:

```csharp
var orders = new List<Order>();

await foreach (var page in client.Paginators.Query(request).Responses)
    orders.AddRange(page.Items.Select(Order.OrderMarshaller.Unmarshall));
```

## Save only new items

This expression uses no value, so pass any order, but not `null`:

```csharp
var isNew = Order.OrderMarshaller.ToAttributeExpression(
    order,
    (db, _) => $"attribute_not_exists({db.Id})"
);

await client.PutItemAsync(new PutItemRequest
{
    TableName = "Orders",
    Item = Order.OrderMarshaller.Marshall(order),
    ConditionExpression = isNew.Expressions[0],
    ExpressionAttributeNames = isNew.Names
});
```

> [!WARNING]
> Leave out `ExpressionAttributeValues` when no expression uses a value, because DynamoDB rejects an empty one. The same goes for `ExpressionAttributeNames` without names.

## More expressions

The text is a normal [DynamoDB expression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.OperatorsAndFunctions.html), so all operators and functions work:

| To | Write |
|---|---|
| Update a nested member | `SET {db.Address.City} = {arg.City}` |
| Count up, also the first time | `SET {db.Visits} = if_not_exists({db.Visits}, {arg.Zero}) + {arg.One}` |
| Add to a list | `SET {db.Tags} = list_append({db.Tags}, {arg.Tags})`, where `arg.Tags` is a list too |
| Add to a set | `ADD {db.Colors} {arg.Colors}` |
| Change an element of a list | `SET {db.Tags}[0] = {arg.Tag}`. The index goes **after** the brace |
| Change a value in a dictionary | `SET {db.Scores}.math = {arg.Score}` |
| Match one of several values | `{db.Status} IN ({arg.First}, {arg.Second})`, because a list is one value |
| Use an argument that is one value | `SET {db.Note} = {arg}` with `ArgumentType = typeof(string)` |

## `null`

`Marshall` leaves out members that are `null`, but `SET` with `null` saves `NULL`. To remove the attribute instead, check the value you pass in, here `note`. `arg.Note` is never `null`, because it is a placeholder such as `:p1`:

```csharp
(db, arg) => note is null
    ? $"SET {db.Status} = {arg.Status} REMOVE {db.Note}"
    : $"SET {db.Status} = {arg.Status}, {db.Note} = {arg.Note}"
```

| Condition | Missing attribute | Saved `NULL` |
|---|---|---|
| `attribute_not_exists({db.Note})` | Matches | No match |
| `{db.Note} = {arg.Note}` with `null` | No match | Matches |

- The key of an index can't be `NULL`, so use `REMOVE` when the value is `null`.
- `{arg.Address.City}` throws when `Address` is `null`.
