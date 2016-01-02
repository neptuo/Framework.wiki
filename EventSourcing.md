**EventSourcing** is a implementation package for concepts defined in [[Commands]], [[Events]] and [[Models]]. The root namespace of this package is Neptuo and implementation classes are placed in corresponding namespaces where contracts are placed.

In this package, state of the object is represented as stream of events that the object passed through. Using this approach your objects remain all of its history.

### Models

Package contains base class for domain objects, called `AggregateRoot`. An object of this type contains `Guid` identifier for unique identification. Any change of its state is made by public methods which execute some logic and express new state by stream of events to be saved. 

Persisting such an `AggregateRoot` is as simple as storing this stream of events to the undelaying storage. On the other hand, loading current state means loading all saved events associated to the instance of `AggregateaRoot` and reapplying them on the fresh instance of particular type. This two operations are done by `AggregateRootRepository` which only requires passing instance of the `IEventStreamRepository`.