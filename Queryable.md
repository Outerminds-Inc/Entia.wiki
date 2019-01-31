### Content
- [Description](#description)
- [Usage](#usage)
- [Extensibility](#extensibility)
- [Related](#related)
___

### Description
A queryable is a set of filters that allow to select a subset of [entities](Entity) from the [[world]]. They are mainly used as the `T` parameter in a `Group<T>` since it is the [groups](Group) that give access to the results of a query. They are also used for thread safety analysis.

**A queryable must:**
- be a `struct`
- implement the `IQueryable` empty interface
- have only fields that store another `IQueryable` type (such as `Write<T>`, or `Read<T>`)

** A queryable should:**
- be a `readonly struct`
___

### Usage
```csharp
using Entia;
using Entia.Injectables;
using Entia.Queryables;
using Entia.Systems;

namespace Components
{
    public interface IFrozen : IComponent { }
    public struct TimedFreeze : IFrozen { public float Remaining; }
    public struct AreaFreeze : IFrozen { public Entity Source; }
    public struct IsFrozen : IFrozen { }
    public struct Temperature : IComponent { public float Degrees; }
    public struct Motion : IComponent { public float Speed; }
    public struct Position : IComponent { public float X, Y; }
}

namespace Resources
{
    public struct Time : IResource { public float Delta; }
}

namespace Systems
{
    public struct Unfreeze : IRun
    {
        // The query is defined both by its fields and by the query attribute. 
        // Notice that the query attribute uses an interface as a filter. This adds
        // a filter that includes only entities with at least 1 component that 
        // implements this interface.
        // Interface filters can only appear in query attributes, not in the 'T'
        // parameter of the 'Group<T>' nor as a field of a 'IQueryable' struct.
        [All(typeof(Components.IFrozen))]
        public readonly struct Query : IQueryable
        {
            // Since 'Entity' is a queryable, it can be included as a field of
            // a 'IQuerayble'.
            // It does not add any filtering to the query but will 
            // give access to the 'Entity' associated with the result of the query.
            public readonly Entity Entity;
            // 'Read<T>' with its counterpart 'Write<T>' are very common queryables.
            // It adds a filter that includes only entities that have a
            // 'Temperature' component.
            public readonly Read<Components.Temperature> Temperature;
        }

        public readonly Group<Query> Group;
        public readonly AllComponents AllComponents;

        public void Run()
        {
            // 'item' is of type 'Query'.
            foreach (ref readonly var item in Group)
            {
                // Unpack the group item.
                var entity = item.Entity;
                ref readonly var temperature = ref item.Temperature.Value;
                if (temperature.Degrees > 0)
                {
                    // Using 'Remove' with an interface will remove all components
                    // that implement that interface.
                    AllComponents.Remove<Components.IFrozen>(entity);
                }
            }
        }
    }

    public struct Motion : IRun
    {
        // This is an example of an inlined query. For small queries, it is
        // convenient to be able to define them concisively. It is the
        // equivalent of defining an 'IQueryable' struct that has fields for each
        // generic argument of the 'Group<T>'
        // The 'All' query attribute is useful in this case because only entities
        // that have a 'Temperature' component are desired, but component access
        // is not needed.
        // The 'None' query attribute excludes entities that have at least 1
        // component that implements the 'IFrozen' interface.
        [All(typeof(Components.Temperature)), None(typeof(Components.IFrozen))]
        public readonly Group<
            Read<Components.Motion>, 
            Write<Components.Position>> Group;

        public readonly Resource<Resources.Time>.Read Time;

        public void Run()
        {
            ref readonly var time = ref Time.Value;

            // 'item' is of type
            // 'All<Read<Components.Motion>, Write<Components.Position>>'.
            foreach (ref readonly var item in Group)
            {
                // Unpack the group item.
                // Notice that inlined queries don't have useful names for their
                // members.
                ref readonly var motion = ref item.Value1.Value;
                ref var position = ref item.Value2.Value;
                position.X += motion.Speed * time.Delta;
            }

            // This is another valid and more concise syntax.
            foreach (var (motion, position) in Group)
                position.Value.X += motion.Value.Speed * time.Delta;
        }
    }
}
```
___

### Extensibility
It is possible to define how a queryable should be constructed by specifying a default implementation of an `Querier<T>` and linking it using the generic interface `IQueryable<T>`.

```csharp
using Entia;
using Entia.Modules;
using Entia.Modules.Component;
using Entia.Modules.Query;
using Entia.Queriers;
using Entia.Queryables;

namespace Queryables
{
    // The 'IQueryable<T>' serves to link the 'IQueryable' with its 'Querier<T>' 
    // implementation in a AOT-friendly way.
    // This queryable acts as a shorthand for the 'Write<T>' queryable.
    public readonly struct Get<T> : IQueryable<Queriers.Get<T>>
        where T : struct, IComponent
    {
        public ref T Value => ref _store[_index];

        // Non-queryable fields can be stored because we specify a querier 
        // implementation.
        readonly T[] _store;
        readonly int _index;

        public Get(T[] store, int index)
        {
            _store = store;
            _index = index;
        }
    }
}

namespace Queriers
{
    public sealed class Get<T> : Querier<Queryables.Get<T>>
        where T : struct, IComponent
    {
        public override bool TryQuery(
            Segment segment,
            World world,
            out Query<Queryables.Get<T>> query)
        {
            // Retrieve cached metadata associated with the component type 'T'.
            ref readonly var metadata = ref ComponentUtility.Concrete<T>.Data;

            // Checks if the segment will contain entities that have components 
            // of type 'T'.
            if (segment.Mask.Has(metadata.Index))
            {
                // The 'Query<T>' must be able to build the queryable using the 
                // index in the segment.
                query = new Query<Queryables.Get<T>>(
                    index => new Queryables.Get<T>(segment.Store<T>(), index),
                    metadata);
                return true;
            }

            query = default;
            return false;
        }
    }
}
```
___

### Related
- [[Entity]]
- [[Component]]
- [[System]]
- [[Group]]
- [[Resource]]
- [[Injectable]]