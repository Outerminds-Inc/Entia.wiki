### Content
- [Description](#description)
- [Usage](#usage)
- [Related](#related)
___

### Description
A phase describes an execution 'time' that is executed as a block. This means that a phase must be completely executed before another can execute. Phases are executed through a controller using its `Run<T>` method. They are linked with system interfaces by schedulers.

**A phase must:**
- be a `struct`
- implement the `IPhase` empty interface

**A component should:**
- contain only `public` instance non-readonly fields (no methods, constructors, properties, events, etc.)
- **not** have fields that stores an _Entia_ type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], an [[injectable]], etc.)
___

### Usage
___

### Related
- [[System]]
- [[Controller]]
- [[Node]]