### Description
A message is conceptually similar to a [[component]] in that it is an inert chunk of data, but it is not associated with an [[entity]] and it is ephemeral in nature: once consumed, it no longer exists. Messages allow thread-safe anonymous communication between systems and between _Entia_ and other parts of a game.

3 parts make up the messaging system:
- The `Emitter<T>` emits message such that others can consume them.
- The `Receiver<T>` receives emitted message and enqueues them in a thread-safe queue. To process those messages, they must be dequeued which consumes them.
- The `Reaction<T>` reacts immediately to an emitted message. To process those messages, a consumer must register a callback to the reaction which will be called by the emitter. Reactions allow for reactive systems.

**A message must:**
- be a `struct`
- implement the `IMessage` empty interface

**A message should:**
- contain only `public` instance non-readonly fields (no methods, constructors, properties, events, etc.)
- **not** have fields that stores an _Entia_ type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], an [[injectable]], etc.) except for an [[entity]].

### Usage
```csharp
```

### Related
- [[System]]