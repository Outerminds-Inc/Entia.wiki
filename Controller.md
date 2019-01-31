### Content
- [Description](#description)
- [Usage](#usage)
- [Related](#related)
___

### Description
A controller is a wrapper around a execution [[node]]. It analyses, builds, executes and manages the state of its [[node]] based on each execution [[phase]].
___

### Usage
```csharp
using Entia;
using Entia.Core;
using Entia.Modules;
using Entia.Nodes;
using Entia.Systems;
using static Entia.Nodes.Node;

namespace Resources
{
    public struct Game : IResource { public bool Quit; }
}

public static class Game
{
    // This should contain actual systems to be useful.
    public static readonly Node Node = Sequence();

    public static void Run()
    {
        var world = new World();
        // Retrieve the 'Controllers' module.
        var controllers = world.Controllers();
        var resources = world.Resources();

        // 'Control' returns a 'Result<T>' so the success case has to be extracted.
        // If it fails, we do nothing in this case.
        var result = controllers.Control(Node);
        if (Result.TryValue(result, out var controller))
        {
            // This resource will allow the application to close.
            ref var game = ref resources.Get<Resources.Game>();

            // A typical execution routine.
            controller.Initialize();
            while (!game.Quit) controller.Run();
            controller.Dispose();
        }
    }
}
```
___

### Related
