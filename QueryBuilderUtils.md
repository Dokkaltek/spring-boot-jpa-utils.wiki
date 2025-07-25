# Query building utilities

`QueryBuilderUtils` is a class that contains some methods to build common parts of queries. They are mostly used to generate the internal parts of the repositories, but you can use some of their methods if you want to implement some custom method.

<br>

## Query column names

There are a few methods that will generate fragments of queries so that you can adapt them for your use cases.

You can generate the columns of an entity joined by commas like `id, name, age ....`:

``` java
// This gets the columns of the entity joined by commas in a similar order on how they appear in the class
// You can specify if it should use the native column names or the field names for JPQL queries in the boolean
StringBuilder joinedEntitycolumns = QueryBuilderUtils.getJoinedEntityColumns(entity, true);

// If you want to make sure that one of the id fields appears first in the join, you can use the following method
// Since it's mainly aimed for native queries, it doesn't have a boolean to flag if it's native or not
joinedEntitycolumns = QueryBuilderUtils.getJoinedEntityColumnsWithIdFirst(entity, "id");
```

<br>

## Query parts

You can generate the `where (primary key values check)` part of the query filtering by the entity primary key values:

``` java
// This returns a QueryData object with the query part as a string and the positionBindings with the where parts.
// The boolean at the end specifies if it's a native query or not
QueryData columnsQueryPart = QueryBuilderUtils.getWhereClauseFilteringByPrimaryKeys(List.of(1L, 2L), TestEntity.class, "mt", false);
```

You can generate the `(table columns) VALUES (column values)` section of an insert:

``` java
Map<Integer, Object> bindings = new HashMap<>();

// You can specify if it should be generated for a native query using the ending boolean
StringBuilder columnsQueryPart = QueryBuilderUtils.getEntityColumnsIntoValues(entity, bindings, true);

// If you are using an entity where we need to calculate the sequence for the insert instead, you can pass the id and sequence name
columnsQueryPart = QueryBuilderUtils.getEntityColumnsIntoValuessWithSequence(entity, bindings, "id", "test_entity_sequence_name");
```

You can also generate the same but for multiple inserts, so that it's like `(columns) VALUES (values), (more values) ...`:

``` java
List<TestEntity> sampleEntityList = List.of(entity, entity2);
Map<Integer, Object> bindings = new HashMap<>();
QueryData columnsQueryData = QueryBuilderUtils.getMultipleEntityColumnsIntoValues(sampleEntityList, bindings, true);

// If you are using an entity where we need to calculate the sequence for the insert instead, you can pass the id and sequence name
columnsQueryData = QueryBuilderUtils.getMultipleEntityColumnsIntoValuesWithSequence(sampleEntityList, bindings, "id", "test_entity_sequence_name");
```

You can generate the `SET (column = value, ....) WHERE (primary key where clause)` part of an update statement:

``` java
List<EntityField> entityFields = EntityReflectionUtils.getEntityColumns(entity);

// You can specify the boolean to set it as native query or not
QueryData queryData = QueryBuilderUtils.generateUpdateColumnsAndWhereClause(entityFields, true);
```

You can generate the `INTO (columns) VALUES (column values)` part of an insert statement:

``` java
Map<Integer, Object> bindings = new HashMap<>();

// You can specify the boolean to set it as native query or not
StringBuilder intoStatement = QueryBuilderUtils.generateIntoStatement(entity, bindings, true);
```

<br>

## Complete queries

You can generate complete INSERT, UPDATE or DELETE statements:

``` java
// You can use the boolean at the end of the methods to specify if they are native or not

// Insert
QueryData insert = QueryBuilderUtils.generateInsertStatement(entity, false);

// Insert multiple entities
QueryData multiInsert = QueryBuilderUtils.generateMultiInsertStatement(entityList, false);

// Insert multiple entities with sequence
QueryData multiInsert = QueryBuilderUtils.generateMultiInsertWithSequenceId(entityList, "id", "test_entity_sequence_name");

// Update
QueryData update = QueryBuilderUtils.generateUpdateStatement(entity, false);

// Partial update, where you specify the fields to generate
QueryData partialUpdate = QueryBuilderUtils.generateUpdateStatement(entity, Set.of("name"), false);

// Delete
QueryData delete = QueryBuilderUtils.generateInsertStatement(entity, false);
```

You can also generate Oracle-specific `INSERT ALL` statements:

``` java
// Insert all for oracle, accepts to enter different lists of different entities
QueryData insertAll = QueryBuilderUtils.generateOracleInsertAllStatement(entityList, differentEntityList);

// This will generate an insert all for an entity list that accepts sequences to be used by using insert all + insert with select + UNION
QueryData insertAllWithSequence = QueryBuilderUtils.generateOracleInsertAllWithSequenceId(entityList, "id", "test_entity_sequence_name");
```

You can also remove the position placeholders from the queries:

``` java
QueryData insert = QueryBuilderUtils.generateInsertStatement(entity, true);

// This method can be useful if you want to send the generated statement to a PreparedStatement
String insertWithoutPositionNumbers = QueryBuilderUtils.clearPositionPlaceholderIndexes(insert.getQuery());
```

<br>

## Batch queries

You can generate batch inserts (by default they will have the position index on the placeholders, it's up to you to remove them):

``` java
// Batch insert
List<BatchData> batchInserts = QueryBuilderUtils.generateBatchInserts(entityList, 100);

// Batch update
List<BatchData> batchInserts = QueryBuilderUtils.generateBatchUpdates(entityList, 100);

// Batch delete
List<BatchData> batchInserts = QueryBuilderUtils.generateBatchDeletes(entityList, 100);

// Batch inserts with sequence
// You pass a specific helper object to specify the sequence name, sequence field, allocation size, and the entities to add
EntriesWithSequence entriesWithSequence = new EntriesWithSequence("test_entity_sequence_name", "id", 1, entityList);
List<BatchData> batchInserts = QueryBuilderUtils.generateBatchInsertsWithSequence(entriesWithSequence, 100);
```