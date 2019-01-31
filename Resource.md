### Content
- [Description](#description)
- [Usage](#usage)
- [Related](#related)
___

### Description
A resource is conceptually the same as a [[component]] (an inert chunk of data) but it is not associated with an [[entity]]. This means that it lives in a [[world]]-global scope. Another difference is that a resource does not need to be created, it always exists. If a resource needs to be initialized, it should be done at [[world]] creation time. A typical usage of resources is to store global game settings.

**A resource must:**
- be a `struct`
- implement the `IResource` empty interface

**A resource should:**
- contain only `public` instance non-readonly fields (no methods, constructors, properties, events, etc.)
- **not** have fields that stores an _Entia_ type (such as a [[component]], a [[system]], a [[message]], a [[queryable]], an [[injectable]], etc.) except for an [[entity]].
___

### Usage
```csharp
using System;
using System.Diagnostics;
using Entia;
using Entia.Injectables;
using Entia.Systems;

namespace Resources
{
    // This resource holds the delta time.
    public struct Time : IResource
    {
        public TimeSpan Delta;
        public TimeSpan Total;
    }
}

namespace Systems
{
    public struct UpdateDeltaTime : IInitialize, IRun
    {
        // An injectable that gives access to the resource.
        public readonly Resource<Resources.Time> Time;

        Stopwatch _watch;
        TimeSpan _previous;

        public void Initialize() => _watch = Stopwatch.StartNew();

        public void Run()
        {
            ref var time = ref Time.Value;
            var elapsed = _watch.Elapsed;
            time.Delta = elapsed - _previous;
            time.Total = elapsed;
            _previous = elapsed;
        }
    }
}
```
___

### Related
- [[System]]
- [[Injectable]]