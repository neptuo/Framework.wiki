**DomainModels** provides contracts for modeling domain models and accessing them. Each domain model implementes interface `IDomainModel<TKey>`, where TKey is type implementing `IKey`. 

Instance of this `TKey` uniquely identifies domain model. Based on this, there interfaces for loading model by `IReadOnlyRepository` and saving by `IRepository`.

### Keys

Interface `IKey` abstract values that uniquely identifier instance of domain model. In the most common scenario, this is realized by ID field/column, so common `Int32Key` with ID property is included. But advanced scenarios may include more fields and can be use-case specific, so `IKey` provides abstract to group thes fields together for simple and straight forward model identification.

This key can be easily serialized and transfered over the wire and on the other side deserialized by generic code, so many code lines can be abstract and reused.

### Domain repositories

Domain models are designed for editing values (and optionaly showing detail of single item). With this in mind, repositories typically supports two actions, loading instance by key, and saving/creating existing/new instance. 

For these purposes, there are designed to generic interfaces, one for reading only (`IReadOnlyRepository`), and one with supported for saving changes (`IRepository` which extends `IReadOnlyRepository`). These interfaces takes as generic arguments type of domain model and type of key.

**Example repository usage**

This example shows how use domain repository and model to execute command (in terms of CQRS). Command handler at first loads domain model/aggregate, executes action and stores model back to the repository.

```C#

private readonly IRepository<Reservation, Int32Key> repository;
private readonly IEventDispatcher eventDispatcher;

public ConfirmReservationCommandHandler(IRepository<Reservation, Int32Key> repository, IEventDispatcher eventDispatcher) 
{
    Ensure.NotNull(repository, "repository");
    Ensure.NotNull(eventDispatcher, "eventDispatcher");
    this.repository = repository;
    this.eventDispatcher = eventDispatcher;
}

public void Handle(ConfirmReservationCommand command)
{
    Reservation reservation = repository.Find(command.ReservationKey);
    if(reservation == null)
        eventDispatcher.Publish(new ReservationNotFoundEvent(command.ReservationKey));

    reservation.Confirm();
    repository.Save(reservation);
    eventDispatcher.Publish(new ReservationConfirmed(command.ReservationKey));
}



```