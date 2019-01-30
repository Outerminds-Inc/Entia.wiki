### Description
A resource is conceptually the same as a [[component]] (an inert chunk of data) but it is not associated with an [[entity]]. This means that it lives in a [[world]]-global scope. Another difference is that a resource does not need to be created, it always exists. If a resource needs to be initialized, it should be done at [[world]] creation time. A typical usage of resources is to store global game settings.

**A resource must:**
- be a `struct`
- implement the `IResource` empty interface

**A resource should:**
- contain only `public` instance non-readonly fields (no methods, constructors, properties, events, etc.)
- **not** have fields that stores an _Entia_ type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], an [[injectable]], etc.) except for an [[entity]].

### Usage
```csharp
```

### Related