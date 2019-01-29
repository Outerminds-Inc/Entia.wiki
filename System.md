### Description
A system holds the logic of the game. It can be thought as an [[entity]] processor since a typical system will [query](Queryable) a subset of [entities](Entity) and process their [components](Component) in some way. To accomplish this, a system can claim parts of the [[world]] as [injectables](Injectable) by declaring `public` fields of an `IInjectable` type.

### Related
- [[Entity]]
- [[Component]]
- [[Injectable]]
- [[Phase]]