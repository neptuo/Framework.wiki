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