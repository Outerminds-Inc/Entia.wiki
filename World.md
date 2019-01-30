### Description
A world is a collection of modules and as such, it is the main point of extensibility in the framework. Any implementation of the empty interface `IModule` can be added to a world and will be accessible anywhere that world is accessible. Modules are responsible to implement the functionality of _Entia_ and to store and process the state of the world. Most modules are also extensible in themselves. This is what makes _Entia_ a truly adaptable framework for any game development setup. Below is a list of already implemented modules.

### Modules
- Analyzers
- Builders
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