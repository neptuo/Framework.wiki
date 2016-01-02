**Events** provides a way to decouple processes in an complex application. Communication between two (or more) parts of the application is abstracted by an event bus POCO-style class describing parameters of the event.

### Event types

The events are aggregated by the type of event parameters.

```
public class UserRegistered
{
    public Int32Key NewUserKey { get; private set; }

    ...
}
````

As you can see, events are named is pass tence and are immutable. It's because an event represents action that already occurred an thus should be modified. The event object can be of any type, user or system defined. 

### Handlers

Each event has registered handlers, processes that needs to know about particular changes. The cardinality of these handlers of from zero (no one is interested in the particular event) to N (every wants to hear about changes). Such handler must implement `IEventHandler` with particular type of the event and register itself to the `IEventHandlerCollection` (this is registration is implementation specific and it depends how the used implementation of `IEventDispatcher` works.

### Dispatching

 