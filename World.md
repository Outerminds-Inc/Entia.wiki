### Content
- [Description](#description)
- [Modules](#modules)
- [Usage](#usage)
- [Related](#related)
___

### Description
A world is a collection of modules and as such, it is the main point of extensibility in the framework. Any implementation of the empty interface `IModule` can be added to a world and will be accessible anywhere that world is accessible. Modules are responsible to implement the functionality of _Entia_ and to store and process the state of the world. Most modules are also extensible in themselves. This is what makes _Entia_ a truly adaptable framework for any game development setup. Below is a list of already implemented modules.
___

### Modules
- Analyzers
- Builders
- Cloners
- Components
- Controllers
- Dependers
- Entities
- Groups
- Injectors
- Messages
- Queriers
- Resources
- Schedulers
___

### Usage
```csharp
using Entia;
using Entia.Modules;
using Entia.Systems;

namespace Components
{
    public struct Happiness : IComponent { public int Value; }
    public struct IsEcstatic : IComponent { }
}

namespace Messages
{
    public struct OnBecameHappy : IMessage { public Entity Entity; }
}

namespace Resources
{
    public struct Score : IResource { public int Value; }
}

namespace Systems
{
    public struct Everything : IRun
    {
        // The world can be injected in a system since it is an injectable.
        public readonly World World;

        public void Run()
        {
            // The world gives access to all modules and all operations.
            // In some case, it allows to modify its state in unsafe ways to support
            // more specific performance scenarios.
            // Of course, with great power comes great responsibility.
            // Thus, it is highly recommended to use the other injectables
            // to prevent unwanted side-effects and to allow thread safety analysis.

            // Entity operations will be very similar to the 'AllEntities' 
            // injectable.
            var entities = World.Entities();
            // Component operations will be very similar to the 'AllComponents' 
            // injectable.
            var components = World.Components();
            // Resource operations will be very similar to the 'Resource<T>' 
            // injectable.
            var resources = World.Resources();
            // Messages operations will be very similar to the 'Emitter<T>, 
            // Receiver<T>, Reaction<T>' injectables.
            var messages = World.Messages();
            // Most of the other modules implement parts of the Entia framework
            // but that are not very useful in the context of a system.

            var entity = entities.Create();

            if (components.Has<Components.IsEcstatic>(entity))
                entities.Destroy(entity);
            // Set returns true when the component was just added.
            else if (components.Set(entity, new Components.Happiness { Value = 100 }))
                messages.Emit(new Messages.OnBecameHappy { Entity = entity });
            else
            {
                ref var happiness = ref components.Get<Components.Happiness>(entity);
                happiness.Value++;
                messages.Emit(new Messages.OnBecameHappy { Entity = entity });
            }

            ref var score = ref resources.Get<Resources.Score>();
            score.Value++;
        }
    }
}
```
___

### Related
- [[Entity]]
- [[Component]]
- [[Message]]
- [[Resource]]
- [[Injectable]]