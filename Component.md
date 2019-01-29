### Description
A component is a simple block of data that groups a set of properties that belong together such that they can be associated with an [[entity]].

**A component is required to:**
- be a _struct_
- implement the _IComponent_ empty interface
- contain only public instance non-readonly fields (no methods, constructors, properties, events, etc.)
- have no fields of an Entia type except for [[Entity]] (includes [[component]], [[system]], [[message]], [[queryable]], [[injectable]], etc.).

### Usage
```csharp

```