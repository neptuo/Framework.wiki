**Activators** defines some contracts for creating new object instances 'not by `new` operator'.

### IActivator

Interface `IActivator<T>` is a generic context-free contract for creating objects of type `T`. 
For e.g.:

```C#

public class ProductRepositoryActivator : IActivator<IProductRepository> 
{
    private readonly bool useDbRepository;

    public class ProductRepositoryActivator(bool useDbRepository)
    {
        this.useDbRepository = useDbRepository;
    }

    public IProductRepository Create() 
    {
        if (useDbRepository)
            return new SqlProductRepository();

        return new FileProductRepository();
    }
}

```

Beside this simple activator contract these also 'with-context' contract defines as `IActivator<T, TContext>` whose `Create` method takes object type `TContext` as parameter. 
For e.g.:

```C#

public class ProductRepositoryHttpContextActivator : IActivator<IProductRepository, HttpContext> 
{
    public IProductRepository Create(HttpContext httpContext) 
    {
         //TODO: Provide instance of IProductRepository.
         throw new NotImplementedException();
    }
}

```

### IDependencyProvider and IDependencyContainer

These defines contracts for service location. `IDependencyProvider` has method `Resolve`, which takes type to resolve instance of, so `IDependencyProvider` is simple service locator and is read-only - no one can change resolving policy. 
On the other hand, `IDependencyContainer` extends `IDependencyProvider` by adding method for mapping and resolving types.
Beside providing instances, `IDependencyProvider` has one more ability. This ability is to create new scope of `IDependencyContainer`. Scopes are designed for two purposes:

1. Define service lifetime (more in section 'Lifetimes and scopes')
2. Register services, which doesn't make sence in the root scope (for e.g.: user/request specific services).

**Typical usage**

1. At composition root, root dependency container is created and global services are registered. From this point, only `IDependencyProvider` is used (due to `IDependencyContainer` extends `IDependencyProvider`), so no one can change behavior of root container.
2. At some time (for e.g. on start every HTTP request), we use the root dependency provider and calls it's `Scope` method to create new instance of dependency container. This container will be based on the root provider.
3. We do the user(/request)-specific services registration into the newly created scope.
4. We use the newly created scope as `IDependencyProvider` for resolving services inside HTTP request.

**Lifetimes and scopes**

Lifetimes of services inside dependency container are based on scopes used in the application. Every scope takes it's name. 
* In the composition root, we typically create _Root_ scope. 
* When HTTP request starts, scope named _Request_ is typically created.
* When view processing start, scope named _ViewProcessing_

**Registering services**