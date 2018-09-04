`Transaction`s are formed of a number of [[Operations]] which will be sent in a single batch to the ContentProvider.

`Transaction`s are not necessarily executed in a single atomic database operation. If some of the `Operation`s with the `Transaction` are "yield points" (created with the `Yieldable` decorator), the ContentProvider is allowed to commit the transaction partially up to this operation. If any subsequent operation fails, operations executed before the yield point will not be rolled back.

`Transaction`s are immutable, which means when extending a `Transaction` with more `Operation`s, a new `Transaction` is created which contains the previous `Operation`s as well as the new ones. The old `Transaction` remains unchanged. However, when committing a `Transaction`, the ContentProvider state will change and commiting the same `Transaction` again (although possible) will cause all the operations being executed again, possibly with unwanted effects or errors.

## Creating Transactions

By design you have to start with an empty `Transaction` and add `Operation`s afterwards, like so:
```Java
Transaction tr = new BaseTransaction();
tr = tr.with(new Seq<>(operation1, operation2, operation3));
tr = tr.with(new Seq<>(operation4, operation5, operation6));
```
This creates a `Transaction` with six `Operation`s.

## Committing Transactions

In order to commit a `Transaction` you need to provide a `ContentProviderClient` instance for the `ContentProvider` your `Operation`s target.

A successful commit returns a `TransactionContext` which contains information about the result of the transaction. This `TransactionContext` can (and should) be passed on to any subsequent `Transaction` which contains references to rows created in the previous `Transaction`.

Example:
```Java
TransactionContext context = tr.commit(client);
Transaction newTr = new BaseTransaction(context);
newTr.with(new Seq<>(operation7));
```
Failing to pass the correct `TransactionContext` may result in errors or undesired results if a `VirtualRowSnapshot` can not be resolved to the row id of the row it created in a previous commit.