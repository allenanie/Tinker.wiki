v0.15 (in development):

Tinker-file gets an update. Instead of relying on crude `Scala.io` combined with Java NIO (people are fighting over here anyway: https://github.com/scala/slip/issues/19), we opt to use Better-files which is a thin wrapper around Java NIO.

We will also build an update on file processing.

v0.14:

Tinker-core gets a total re-written:

1. Adding `TypedRow` to replace `NormalRow`.
2. Break DataStructure class (because it has confusing functionalities) down to DataSelect, DataStruct, Schema for data structure description purposes.
3. Adding safe runtime type conversion. 
4. Native modules that do not support updates are removed temporarily, and will be added in next release.

v0.13: 

1. added testing for parallel module. Further integrate with Akka Flow Graph as well as iterator approach to provide flexible and easy processing integration. 
2. Introduced `DataStruct` class (truncated version of `DataStructure`), `Index` which supports row selecting query like `5 to last` or `"SentenceColumn" to last`.
3. Redesign the library, no more construction of algorithm classes such as `Parser`. Algorithmic components are attached to `DataContainer` as mix-in, relying on self-type to get information of the data container.
4. Added `toTab()` and `toCSV()` for `DataContainer` class to massively improve usability. Also changed parallelism or sequential execution based on whether to pass in `core = 5` as argument.
5. Redesign `NormalRow` (discard current HashMap design). Prefer a `Vector` approach for speed, and for the order of item.

Notice: all v0.13 features are finished, but in order to take full effect of them, v0.14 must be introduced first.

v0.12: 

Official alpha-release. Cleaned legacy code (version 0.10 old APIs are gone). Added NLP components on top of Tinker-core. Slight performance increase. Documentation major update.

v0.11

  We are undergoing a redesign for the alpha release (finally not "pre-alpha" anymore). New design includes the elimination of module hiearchy (you can inherit them however you want), simplified linearization design, unified type system for RowIterator, incorporating Akka-Stream 1.0M4 and Akka Stream-graph.

  We now define higher modules (you can extend them for customization), but when assemble the actual object, only use lower modules with actual implementations.

  This version is not stable, all new modules are not ready, but old modules are still usable.

v0.10 
 
   first official pre-alpha release with workable APIs