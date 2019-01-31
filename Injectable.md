### Description
An injectable is an encapsulation of a subset of all the [[world]] operations that can guarantee a certain usage of those operations. They are automatically injected in a [[system]]'s `public` fields and are used for thread-safety analysis. Using the most specific injectables in [systems](System), allows thread-safety analysis to be most useful.

### Usage
```csharp
using Entia;
using Entia.Injectables;
using Entia.Queryables;
using Entia.Systems;

namespace Components
{
    public struct Invincibility : IComponent { public float Time; }
    public struct Health : IComponent { public float Current, Maximum; }
}

namespace Messages
{
    public struct DoDamage : IMessage { public float Amount; }
    public struct OnDeath : IMessage { }
}

namespace Resources
{
    public struct Game : IResource
    {
        public bool WillQuit;
        public bool IsPaused;
    }
}

namespace Systems
{
    public struct Kill : ISystem
    {
        // There are many implemented injectables. These are some of them.
        // See the 'Entia.Injectables' namespace to discover all of them.
        public readonly Components<Components.Health> Healths;
        // Notice that more specific injectables may be nested inside a more 
        // general one.
        public readonly Components<Components.Invincibility>.Read Invincibilities;
        public readonly Receiver<Messages.DoDamage> DoDamage;
        public readonly Emitter<Messages.OnDeath> OnDeath;
        public readonly Resource<Resources.Game>.Read Game;
        public readonly Group<Read<Components.Health>> Group;
        // The world is a valid injectable but will prevent thread-safety analysis
        // since is statically unpredictable.
        public readonly World World;
    }
}
```

### Extension
```csharp
```

### Related