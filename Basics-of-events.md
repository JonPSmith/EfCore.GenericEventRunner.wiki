# The basics of events

Events are massages that are held in an instance of an entity class (i.e. a class that EF Core maps to a database) and convey that a certain event has happened and needs processing by a *event handler*. Events often sends over data in the event which is given to the appropriate event handler. A event must inherit the `IEntityEvent` interface (which is empty, and use a placeholder). 

```c#
public class TaxRateChangedEvent : IEntityEvent
{
    public TaxRateChangedEvent(decimal newTaxRat)
    {
        NewTaxRate = newTaxRate;
    }

    public decimal NewTaxRate { get; }
}
```

To add an event to an entity class (which must be setup - see [setting up your entity](https://github.com/JonPSmith/EfCore.GenericEventRunner/wiki/Setup:-Entity-classes)) by calling its `AddEvent` method. There are three types of event in EfCore.GenericEventRunner, Before, During and After (see next section for a fully descrition of each event type). Here is an example of adding an Before event to an entity class using the `AddEvent` method when a property changes.

```c#
private decimal _taxRatePercent;
public decimal TaxRatePercent
{
    get => _taxRatePercent;
    private set
    {
        if (value != _taxRatePercent)
            AddEvent(new TaxRateChangedEvent(value));
        _taxRatePercent = value;
    }
}
```

 The `AddEvent` method defaults to a Before event because it is the main event type. But if you want to add a During or After event type you can define that in the second parameter of the `AddEvent` method. e.g.

```c#
AddEvent(new OrderReadyToDispatchEvent(DispatchDate), EventToSend.AfterSave);
```

## Explaining the three different types of events

There are three types of events that EFCore.GenericEventRunner supports. They are:

### 1. Before events (known as domain events).        

Before events are run before SaveChanges/SaveChangesAsync is  called. This type of event is great for triggering some business logic (held in your event hander) to deal with a side effect of the entity class/property being changed. 

See [this example](https://www.thereformedprogrammer.net/a-robust-event-driven-architecture-for-using-with-entity-framework-core/#first-benefit-separation-of-concerns) which shows how a seemly simple changes to a location had big side effect (changing the sales tax code of a job). This is a great example of using Before events to handle the recalc of the sales tax separately from the mundane change of the location's State/County. 


### 2. During events (known as integration events)  

These are run within a transaction after  SaveChanges/SaveChangesAsync has been called, but before the transaction's `Commit` has been called. This type of event is normally used for talking to a separate part of your application, or say an external service. You use this when you want to ensure the update of the local database not goes ahead if the other external part/service was successful. Think of this glueing the two parts: the local database update and the external action together - both only work if both are successful.

See [this example](https://www.thereformedprogrammer.net/building-a-robust-cqrs-database-with-ef-core-and-cosmos-db/#updating-the-databases-in-a-secure-manner) of this type of event to make sure two databases are in step with each other, i.e. only if second database is successfully updated will the first database's updates are committed. 

*NOTE: EFCore.GenericEventRunner didn't support During events when I wrote that article, but EFCore.GenericEventRunner 2.1 and above supports During events.* 

### 3. After events     

These are run after the SaveChanges/SaveChangesAsyncmethod has finished successfully. This type of event is useful to say send an email once you are sure that the Order has been checked and written to the database. Also good for clearing a cached version of the entity that has been successfully updated.

