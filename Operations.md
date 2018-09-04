The `Operation` type represents actions performed on a ContentProvider.

In general there are three different kinds of `Operation`s:

*Insert*, *Update* and *Delete*. The names pretty much speak for themselves.

The ContentProvider framework provides a fourth one: *Assert*.

Although *Assert* `Operation`s don't modify any data they can still be useful. An Assert fails if the selected row(s) don't contain the data of the Operation. This allows for Atomic "Compare & Swap" type operations on ContentProviders. For instance you can "assert" the version number of a `RawContact` in the ContactsProvider before doing any modifications, ensuring you operate on the version of the contact you expect.

In addition, ContentPal offers many `Operation` decorators which affect the result of an `Operation`.

## Insert

An `Insert` `Operation` is used to insert a new database row.

Example:
```java
transaction.with(
    new Seq<>(
        // when committed, insert a new row with "data" into "table"
        new Insert<>(table, data)
    )
);
```

Since `Operation`s are immutable, an `Insert` can also be used as a "blue print" for multiple new rows. `Populated` is an `Operation` decorator which adds more data to the operation.

Example:
```java
Operation<TableType> bluePrint = new Insert<>(table, data);
transaction.with(
    new Seq<>(
        // when committed, insert a new row with "data" and row1data into "table"
        new Populated<TableType>(row1Data, bluePrint),
        // when committed, insert a new row with "data" and row2data into "table"
        new Populated<TableType>(row2Data, bluePrint),
        // when committed, insert a new row with "data" and row3data into "table"
        new Populated<TableType>(row3Data, bluePrint)
    )
);
```

## Update

The `Put` `Operation` updates an existing or virtual row (see [[VirtualRowSnapshot]]). It's called `Put` because it's not a pure "update". When being used with a `VirtualRowSnapshot` it actually inserts a new row. The difference to `Insert` is, the row can be referred to in subsequent `Operation`, for instance as a foreign key. In that sense, it "updates" the "virtual row" to become an "actual row".

Example:
```java
RowSnapshot<TableType> row = new VirtualRowSnapshot<>(table);
transaction.with(
    new Seq<>(
        // when committed, insert a new row with "data" into "table"
        new Put<>(row, data),
        // when committed, update the row just inserted with "moreData"
        new Put<>(row, moreData)
    )
);
```

## Delete

The `Delete` `Operation` deletes a ContentProvider row identified by a `RowSnapshot`.

Example:
```java
transaction.with(
    new Seq<>(
        // when committed, delete the given row
        new Delete<>(row)
    )
);
```

## Assert

The `Assert` `Operation` verifies an assumption about a row identified by a `RowSnapshot`.

Example:
```java
transaction.with(
    new Seq<>(
        // when committed, check if the given row contains the given data
        new Assert<>(row, data),
        // if the check was successful, update the row with new data (otherwise the transaction fails)
        new Put<>(row, newData)
    )
);
```

