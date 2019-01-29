### Description
A system a piece of logic of a game. It can be thought as an [[entity]] processor since a typical system will [query](Queryable) a subset of [entities](Entity) and process their [components](Component) in some way. To accomplish this, a system can claim parts of the [[world]] as [injectables](Injectable) by declaring `public` fields of an `IInjectable` type. All types under the namespace `Entia.Injectables` are such [injectables](Injectable).

A system has to implement at least one of the `ISystem` interfaces found under the namespace `Entia.Systems`. Each one of these system interfaces will be executed during a specific execution [[phase]].

A system may also be reactive if it implements at least one of the system interface `IReact<T>`. The type `T` is a [[message]] type and the `IReact<T>` method will be called immediately when a [[message]] of that type is emitted.

**A system must:**
- be a `struct`
- implement at least one of `ISystem` interfaces which can be found under the namespace `Entia.Systems`
- have its `public` instance fields have [injectables](Injectable) types
- store state as `private` instance fields

**A system should:**
- never refer to another system (to share logic between systems, use utility functions)
- have no fields that store another _Entia_ type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], etc.) except for an [[entity]] or [[injectable]].

### Usage
```csharp
```

### Related
- [[Entity]]
- [[Component]]
- [[Message]]
- [[Injectable]]
- [[Phase]]