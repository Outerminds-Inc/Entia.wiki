### Description
A component is a simple block of data that groups a set of properties that belong together such that they can be associated with an [[entity]]. They are meant to be simple, predictable, serializable and inert and as such, they should never hold any logic (meaning no methods, properties, contructors, events, etc.). If you need helper logic to create the component or to process it, use utility or extension functions that are defined externally to the component.

**A component must:**
- be a _struct_
- implement the _IComponent_ empty interface

**A component should:**
- contain only public instance non-readonly fields (no methods, constructors, properties, events, etc.)
- have no fields of an Entia type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], an [[injectable]], etc.) except for [[Entity]] .

### Usage
```csharp
using Entia;

namespace Components
{
    public struct Position : IComponent
    {
        public float X;
        public float Y;
        public float Z;
    }

    public struct Target : IComponent
    {
        // An Entity field can be used to link data together.
        public Entity Entity;
    }
}

namespace Utilities
{
    // Logic related to 'Components.Position' is implemented via an external utility class.
    // This keeps the component definition as minimal as possible.
    public static class Position
    {
        public static Components.Position Create(float x = 10f, float y = 10f, float z = 10f) =>
            new Components.Position { X = x, Y = y, Z = z };

        // The 'ref' keyword is essential here since the 'Position' struct is being mutated.
        // Without it, a copy of the component would be modified, which would result in no effect.
        public static void Add(ref this Components.Position position, in Components.Position value)
        {
            position.X += value.X;
            position.Y += value.Y;
            position.Z += value.Z;
        }
    }
}
```