v0.11 Alpha

  We are undergoing a redesign for the alpha release (finally not "pre-alpha" anymore). New design includes the elimination of module hiearchy (you can inherit them however you want), simplified linearization design, unified type system for RowIterator, and a new parallel by default design with Scala Future and Parallel Collection (getting rid of Akka Stream).

  We now define higher modules (you can extend them for customization), but when assemble the actual object, only use lower modules with actual implementations.