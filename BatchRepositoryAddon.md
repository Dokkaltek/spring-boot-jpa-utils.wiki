# BatchRepositoryAddon

`BatchRepositoryAddon` is a repository addon intended to perform mass operations or batch operations on the database by making use of JDBC match operations with `PreparedStatement`s, or by using multi inserts available in some databases.

Since these are intended to be batch methods, all methods return void, since they are suposed to skip checks and just perform the operation.

For them to work correctly you should make sure to escape reserved column names on your entities `@Column` annotations if they use any reserved key name from your database vendor. Each database might have different ways of escaping these (for mysql for example it uses backticks (`) while in Oracle it uses doble quotes (")).

You have 3 configuration parameters that you can override for this class on your application.yml:

``` yaml
repository:
    jdbc-batching:
        batch-size: 500 # Specifies the default batch size to use on batch operations
        rewrite-batch-inserts: false # Specifies if insert queries should be rewritten to use multi-insert insert statements per query
        rewritten-insert-size: 10 # The size of insert queries to add to each rewritten multi-insert statement if it's on
```

By default this addon was intended to be used with Mysql, Postgres or Oracle databases, but it will probably work with most databases as far as they use standard SQL syntax. To use certain methods you will need to check if your specific database vendor AND version support the feature.

<br>

## Multi-insert queries

You can create multi-insert queries that would look like `INSERT INTO (Table name) (columns) VALUES (values), (more values) ...`. For Oracle databases lower than version 23, it will use the `INSERT ALL` statement format instead:

``` java
// This will perform an INSERT ALL for oracle databases lower than version 23, otherwise a multi-insert statement
repository.insertAll(List.of(sampleEntity, sampleEntity2));
``` 

In oracle databases you can perform an INSERT ALL operation to insert multiple registries as well as inserting multiple registries in DIFFERENT tables at the same time. For this specific kind of insert you can use this method:

``` java
repository.oracleInsertAll(List.of(sampleEntity, sampleEntity2), List.of(differentEntity, differentEntity2));
```

If you are trying to insert multiple entities with a sequence in oracle, you will need to use this other method instead:

``` java
// For multiple entity collections you will need to create different EntriesWithSequence objects, where it will have to calculate the sequences
// first for all entries as different queries and then insert them with a regular INSERT ALL
// For a single collection it will use INSERT INTO with SELECT along with UNION to generate it in one go
EntriesWithSequence entriesToInsert = new EntriesWithSequence();
entriesToInsert.setSequenceName("test_entity_sequence_name");
entriesToInsert.setSequenceField("id");
entriesToInsert.setAllocationSize(1);
entriesToInsert.setEntries(List.of(sampleEntity, sampleEntity2));
repository.oracleInsertAllWithSequenceId(List.of(entriesToInsert));
```

<br>

## Batch inserts

You can use JDBC batching to insert entries, which will improve speed times specially on entries with sequences, or where you have the id already calculated.

``` java
// You can perform batches of operations of different entities, but each collection will start a new batch
repository.insertAllInBatch(List.of(sampleEntity, sampleEntity2), List.of(differentEntity, differentEntity2));

// You can also bypass the configured batch size and use a specific batch size for one operation in specific
repository.insertAllInBatchOfSize(100, List.of(sampleEntity, sampleEntity2), List.of(differentEntity, differentEntity2));

// You can also perform the same operations with an entity that has a sequence without calculating the sequence before
EntriesWithSequence entriesToInsert = new EntriesWithSequence();
entriesToInsert.setSequenceName("test_entity_sequence_name");
entriesToInsert.setSequenceField("id");
entriesToInsert.setAllocationSize(1);
entriesToInsert.setEntries(List.of(sampleEntity, sampleEntity2));

repository.insertAllInBatchWithSequence(List.of(entriesToInsert));

repository.insertAllInBatchOfSizeWithSequence(100, List.of(entriesToInsert));
```

<br>

## Batch updates

You can use JDBC batching for update operations as well:

``` java
// This uses the configured values to calculate batch size
repository.updateAllInBatch(List.of(sampleEntity, sampleEntity2), List.of(differentEntity, differentEntity2));

// You can also configure to use a specific batch size
repository.updateAllInBatchOfSize(100, List.of(sampleEntity, sampleEntity2), List.of(differentEntity, differentEntity2));
```

<br>

## Batch deletes

You can use JDBC batching for delete operations as well:

``` java
PrimaryKeyEntries primaryKeysToDelete = new PrimaryKeyEntries();
primaryKeysToDelete.setIds(List.of(1L, 2L));
primaryKeysToDelete.setEntityClass(TestEntity.class);

// You can insert as many entities as you want per collection, but they will be done in different batches 
// based on the size and if they are different entities
repository.deleteAllByIdInBatch(primaryKeysToDelete);

// You can also specify the size of the batch in the method
repository.deleteAllByIdInBatchOfSize(100, primaryKeysToDelete);
```