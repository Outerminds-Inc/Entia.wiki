### Content
- [Description](#description)
- [Usage](#usage)
- [Related](#related)
___

### Description
A group is a collection of [[queryable]] items that allows to iterate very quickly over a subset of [entities](Entity) and their [components](Component) specified by the [[queryable]]. Iteration is always done completely contiguously in memory, thus it takes full advantage of the CPU cache and is blazingly fast.
___

### Usage
```csharp
using System.Threading.Tasks;
using Entia;
using Entia.Injectables;
using Entia.Queryables;
using Entia.Systems;

namespace Components
{
    public struct Input : IComponent
    {
        public float Horizontal;
        public float Vertical;
        public bool Jump;
    }

    public struct Motion : IComponent { public float JumpForce, MoveSpeed; }
    public struct Velocity : IComponent { public float X, Y; }
    public struct IsActive : IComponent { }
    public struct IsDisabled : IComponent { }
}

namespace Resources
{
    // This resource holds the delta time that is needed for motion calculations.
    public struct Time : IResource { public float Delta; }
}

namespace Systems
{
    public struct Motion : IRun
    {
        // These attribute will filter out entities that don't have 
        // the 'IsActive' component or that have the 'IsDisabled' component.
        [All(typeof(Components.IsActive)), None(typeof(Components.IsDisabled))]
        public readonly struct Query : IQueryable
        {
            // A queryable can only contain other queryables as fields.
            // Therefore, the component has to be wrapped in a compatible 
            // queryable such as 'Read<T>' or 'Write<T>'.
            // These wrappers are used to give direct access to the component 
            // stores and are used in thread-safety analysis.
            public readonly Read<Components.Input> Input;
            public readonly Read<Components.Motion> Motion;
            public readonly Write<Components.Velocity> Velocity;
        }

        // This group will contain the entities that satify the 'Query'.
        public readonly Group<Query> Group;

        // The query attributes can also be specified on the 'Group<T>' field.
        [All(typeof(Components.IsActive)), None(typeof(Components.IsDisabled))]
        // The query can be inlined using queryable combinators.
        public readonly Group<All<
            Read<Components.Input>,
            Read<Components.Motion>,
            Write<Components.Velocity>>> InlineGroup;

        public readonly Resource<Resources.Time>.Read Time;

        public void Run()
        {
            ref readonly var time = ref Time.Value;
            foreach (ref readonly var item in Group)
            {
                // Unpack the group item.
                ref readonly var input = ref item.Input.Value;
                ref readonly var motion = ref item.Motion.Value;
                ref var velocity = ref item.Velocity.Value;
                Move(ref velocity, input, motion, time.Delta);
            }

            foreach (ref readonly var item in InlineGroup)
            {
                // Unpack the group item.
                ref readonly var input = ref item.Value1.Value;
                ref readonly var motion = ref item.Value2.Value;
                ref var velocity = ref item.Value3.Value;
                Move(ref velocity, input, motion, time.Delta);
            }

            // For critical systems, there is a more performant, but less 
            // convenient and less safe way to iterate.
            for (var i = 0; i < Group.Segments.Length; i++)
            {
                ref readonly var segment = ref Group.Segments[i];
                // 'Segment.Store<T>()' returns the component array where 
                // the components are stored so they can be modified directly.
                var inputs = segment.Store<Components.Input>();
                var motions = segment.Store<Components.Motion>();
                var velocities = segment.Store<Components.Velocity>();

                for (var j = 0; j < segment.Count; j++)
                    Move(ref velocities[j], inputs[j], motions[j], time.Delta);
            }

            // Additionally groups offer a convenient way to iterate in parallel.
            // 'Group.Split()' splits the group in the specified amount of splits 
            // of equal size.
            var delta = time.Delta;
            Parallel.ForEach(Group.Split(10), split =>
            {
                // From here, it is just like iterating on the group.
                foreach (ref readonly var item in split)
                {
                    // Unpack the group item.
                    ref readonly var input = ref item.Input.Value;
                    ref readonly var motion = ref item.Motion.Value;
                    ref var velocity = ref item.Velocity.Value;
                    Move(ref velocity, input, motion, delta);
                }
            });
        }

        static void Move(
            ref Components.Velocity velocity,
            in Components.Input input,
            in Components.Motion motion,
            float delta)
        {
            velocity.X += input.Horizontal * motion.MoveSpeed * delta;
            velocity.Y += input.Vertical * motion.MoveSpeed * delta;
            if (input.Jump) velocity.Y += motion.JumpForce;
        }
    }
}
```
___

### Related
- [[Component]]
- [[System]]
- [[Resource]]
- [[Queryable]]
- [[Injectable]]