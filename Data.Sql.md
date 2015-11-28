**Neptuo.Data.Sql** is concept for simple and thin SQL data layer. Here are some thoughts on design. Implementation is currently far away.

### TableProperies

Class with table properties contains table, joins and computed columns. Base contract is:

```C#

public interface IColumn
{
    Type ValueType { get; }
}

```

and the generic version for specifying generic return type (for reading values, described later):

```C#

public interface IColumn<T> : IColumn
{ }

```

