**Behaviors** provides abstractions and base classes for implementing custom interception. Such interception is used in pipelines for [[Services.Jobs|Services.Jobs]], [[Services.Commands|Services.Commands]] and also in [WebStack](../../WebStack). Behavior selection is based on implemented interfaces or used attributes and this selection can done be runtime reflection, manual implementation or dynamically compiled tiny proxy.

### Behavior selection

As mentioned, behaviors can be selection based on various criteria. Most basic is the hand written and in-place compilation of proxy class. This gives you the ability add behavior without any mark on the inner class.

**Interface based provides**

More useful provider is based on implemented interfaces. You can create collection of mappings from _interface_ (used on inner class) to _behavior implementation type_ and than by implementing this interface, you can achieve behavior execution. The _behavior implementation type_ must implement `IBehavior<T>`, where `T` is the required inner class type. This can be of any type, but when implemented using mapped interface, the most appropriate is the of the interface.

```C#

IBehaviorProvider behaviorProvider = new InterfaceBehaviorProvider()
    .AddMapping<ILoggerAware, LoggerAwareBehavior>();

```

With this mapping and implementation of `LoggerAwareBehavior`

```C#

public class LoggerAwareBehavior : IBehavior<ILoggerAware>
{
    public Task ExecuteAsync(ILoggerAware handler, IBehaviorContext context)
    {
        handler.Logger = new Logger();
        return context.NextAsync();
    }
}

```
Any class implementing `ILoggerAware`, and executed inside behavior pipeline, will have the `Logger` property set to instance of the logger.

```C#

public class BackgroundService : ILoggerAware
{
    public ILogger Logger { get; set; }

    ...
}

```

**Attribute based providers**

Like with interfaces, attribute provider works almost the same way. The only difference is that the source type is the attribute type and the trigger to include the behavior is decoration of the inner class by this attribute, for e.g. the `ReprocessAttribute` and `ReprocessBehavior` is implemented this way.

### Executing behavior pipeline*

...

**Compiling tiny proxy for behaviors**

...