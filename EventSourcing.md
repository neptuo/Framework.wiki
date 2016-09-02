**EventSourcing** is a set of implementation package for concepts defined in [[Commands]], [[Events]] and [[Models]] using full CQRS and ES. The root namespace of this package is Neptuo and implementation classes are placed in corresponding namespaces where contracts are placed.

In this package, state of the object is represented as stream of events that the object passed through. Using this approach your objects remain all of its history.

### Models

An application domain project should reference only `EventSourcing.Domains`.

Package contains base class for domain objects, called `AggregateRoot`. An object of this type contains key for unique identification. Any change of its state is made by public methods which execute some logic and express new state by stream of events to be saved. 

> NOTE: I'm not sure if this is true. Currently I think that commands should be part of the domain and so the only interaction by aggregates should be done by commands. If this is true, these methods for changing aggregate state should be internal and accessible only by the command handlers placed in the domain project.
> Aggregate can't implement directly command handlers because command handler must load aggregate from the storage.

Persisting such an `AggregateRoot` is as simple as storing this stream of events to the undelying storage. On the other hand, loading current state means loading all saved events associated to the instance of `AggregateRoot` and reapplying them on the fresh instance of a particular type. This two operations are implemented by `AggregateRootRepository`.

### Events

This part is dedicated to implementation of [[Events]]. As described in the above section, application state is described as a stream of events. To let other parts of an application know about changes, we need to publish the events on an event bus. Also, this publishing must follow ACID of transactions with the repository save operation. 

**Components used by persistent implementation of event delivery**

To accomplish this the `AggregateRootRepository` uses `IEventStore` to save events to an underlying store. Than all events are passed one by one to the `PersistentEventDispatcher`. Each is passed to the registered handlers and if such handler is decorated by `IdentifierAttribute`, information about delivery is persisted using `IEventPublishingStore`.

The implementation of `IEventStore` should store events for two purposes. The first is the permanent application state. The second is for persistent delivery to the handlers decorated with `IdentifierAttribute`. If the application crashes during publishing events, than after rebooting this temporal store is process using `IEventPublishingStore` and events are published to the remaining handlers. The value passed to `IdentifierAttribute` must be unique in the scope of the an application, so `GUID` is ideal candidate.

To accomplish this requirement the event bus is implemented as background process that has shared queue for storing and processing all events. Also there is a persistent storage where is saved for each event a list of handlers that was successfully fired. If the application crashes in the middle of publishing events, on next startup this storage is read through and checked if there are some events that weren't distributed to all handlers.

### Commands

[[Commands]] represents user (or system) input to the domain. As for Events, any Command that was accepted by the infrastructure is saved to the persistent storage and so its execution is guaranteed.

**Components used by persistent implementation of command delivery**

An implementation of `ICommandStore` is used for persisting all commands. Every time a command is passed to the `PersistenCommandDispatcher`, the instance of `ICommandStore` is used to save serialized instance of the command. 

After the command is handled, the instance of `ICommandPublishingStore` is used to save an information about successful delivery. This way we can guarantee that any infrastructure exception or system failure doesn't abort command processing, because the application is reboot, the command is handled again.

### Command handlers

The command handlers are a thin mapping layer between aggregate root methods and commands. Their only responsibility is to load the instance of an aggregate root, call method on it and store back to storage. This process is wrapped in `AggregateRootCommandHandler<T>`. Command handling method can be simple as:

```C#

public Task HandleAsync(PayOrder command)
{
    return Execute(command.OrderKey, order => order.Pay(command.CardNumber));
}

```

Any domain exception should inherit from `AggregateRootException`. There are properties for transferring AggregateKey, where the exception raised, and for CommandKey. This property is useful for pairing any domain exception with a key of the command that cause it. In a `Handle` method we can simply call `WithCommand(commandKey)` and then fluently `Execute(aggregateKey, (aggregate) => ...)` to decorate execution of a method on the aggregate with code, that fills CommandKey on any raised domain exception.