The Before and During event handlers return a `IStatusGeneric` which contains the *status* of the event handler (see [GenericServices.StatusGeneric](https://github.com/JonPSmith/GenericServices.StatusGeneric)). This allows your event handler to return an error, which will abort the save of the data to the database. 

## How to return errors from a Before or During event handler 

The event handler should create a new `StatusGenericHandler` class. By default have no errors in it 
```c#
var status = new StatusGenericHandler();
```

There are a few ways to add an error (see [this ReadMe](https://github.com/JonPSmith/GenericServices.StatusGeneric)), but the normal way is `status.AddError("-- your error message --")`. 

See [this example](https://github.com/JonPSmith/EfCore.GenericEventRunner/blob/master/Infrastructure/BeforeEventHandlers/AllocateProductHander.cs#L31L32) of using the status inside a event handler.

## How to pick up the errors 

### If you call `SaveChanges`  or `SaveChangesAsync`
If your event handler or your SaveChanges\SaveChangesAsync exception handler (see [this link](https://github.com/JonPSmith/EfCore.GenericEventRunner/wiki/Configuration-options#adding-a-exception-handler-when-savechangessavechangesasync-are-called) returns a status with errors it will throw an `GenericEventRunnerStatusException`. You have two ways to get to the errors

1. The `GenericEventRunnerStatusException` message contains a list of all the error messages, delimited by `Environment.NewLine`
2. Your DbContext class has a `IStatusGeneric<int> StatusFromLastSaveChanges` property which contain the status.

### Using SaveChangesWithStatus/Async
If you are using the `IStatusGeneric` a lot, then you can call `SaveChangesWithStatus` or `SaveChangesWithStatusAsync` methods which are the same as SaveChanges\SaveChangesAsync, but returns a status.
