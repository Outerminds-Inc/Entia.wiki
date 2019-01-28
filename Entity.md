### Description
A simple identifier used to group [components](Component) together and are the exclusive way to refer to other groups of [components](Component). In Entia, an entity is implemented using _generational indices_. This means that in the [[entities]] [[module]], there is a index based register that holds every live entity. The indices of that register are reused whenever an entity is destroyed and to ensure that a destroyed entity does not collide with a live one that reused its index, a generation counter is incremented each time an index is reused. So, the identifier inside the entity struct is composed of 32 bits for the index and 32 bits for the generation.

Having an index associated with the entity allows for nearly instant [[component]] lookups while still using the available identifiers efficiently.

### Usage
```csharp
public struct SomeSystem : IRun
{
    public AllEntities Entities;

    public void Run()
    {
        var entity = Entities.Create();
        Entities.Destroy(entity);
    }
}
```