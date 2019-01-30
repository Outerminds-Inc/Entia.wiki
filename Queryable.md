### Description
A queryable is a set of filters that allow to select a subset of [entities](Entity) from the [[world]]. They are mainly used as the `T` parameter in a `Group<T>` since it is the [groups](Group) that give access to the results of a query.

**A queryable must:**
- be a `struct`
- implement the `IQueryable` empty interface
- have only fields that store another `IQueryable` type (such as `Write<T>`, or `Read<T>`)

**A queryable should:**
- contain only `public` instance non-readonly fields (no methods, constructors, properties, events, etc.)

### Usage
```csharp
```

### Related
- [[System]]
- [[Group]]
- [[Injectable]]