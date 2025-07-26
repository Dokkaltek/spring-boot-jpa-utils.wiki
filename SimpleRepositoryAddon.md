# SimpleRepositoryAddon

`SimpleRepositoryAddon` is a repository addon that adds extra methods from `EntityManager` along with direct update and delete methods (where it won't get the element by ID first to perform the operations).

By itself it won't be recognized as a repository, so you should extend your repository class with any of the other base JPA repository classes, like CrudRepository or JpaRepository.

``` java
// Sample declaration of a repository extending SimpleRepositoryAddon. It requires to extend from another repository first.
@Repository
public interface TestRepository extends JpaRepository<TestEntity, Long>, SimpleRepositoryAddon {
}
```

Since the addon doesn't take an entity class as parameter, you can use their methods to operate on any entity you want.

<br>

## CRUD methods

The repository tries to expose most `EntityRepository` methods, along with some custom implementations of delete and update operations:

``` java
// Finding an entity by id
Optional<TestEntity> result = repository.find(TestEntity.class, 5L);

// Create a new entry in the database
TestEntity persistedResult = repository.persist(sampleEntity);

// Create a new entry in the database and flush the persist
persistedResult = repository.persistAndFlush(sampleEntity);

// Create more than one entry in the database
List<TestEntity> resultList = repository.persistAll(List.of(sampleEntity, sampleEntity2));

// Create more than one entry in the database and flush each one of them
resultList = repository.persistAllAndFlush(List.of(sampleEntity, sampleEntity2));

// Update entry in the database if it exists, or create a new one if it does exist
TestEntity updatedEntity = repository.merge(sampleEntity);

// Update entry in the database if it exists, or create a new one if it does exist, and then flush it
updatedEntity = repository.mergeAndFlush(sampleEntity);

// Update a list of entries in the database if they exist, or create them if they dont
List<TestEntity> updatedEntities = repository.mergeAll(List.of(sampleEntity, sampleEntity2));

// Update a list of entries in the database if they exist, or create them if they dont, flushing each one
updatedEntities = repository.mergeAllAndFlush(List.of(sampleEntity, sampleEntity2));

// Update an entry in the database filtering by the id of the entity. Only updates if it found a match
boolean wasUpdated = repository.update(sampleEntity);

// Partial update of an entry in the database specifying the fields to update
wasUpdated = repository.update(sampleEntity, Set.of("name"));

// Update a list of entries in the database filtering by their id. Only updates if it found a match
int numberOfUpdatedEntries = repository.updateAll(List.of(sampleEntity, sampleEntity2));

// Partial update of a list of entries in the database specifying the fields to update
numberOfUpdatedEntries = repository.updateAll(List.of(sampleEntity, sampleEntity2), Set.of("name"));

// Removes an entry from an entity from the database
repository.remove(sampleEntity);

// Removes all entries from the list of entities from the database
repository.removeAll(List.of(sampleEntity, sampleEntity2));

// Removes an entry from the database by their id
repository.removeById(1L, TestEntity.class);

// Removes a list of entries from the database by their id
repository.removeAllById(List.of(1L, 2L, 3L), TestEntity.class);
```

<br>

## Additional EntityManager methods

You can also perform other `EntityManager` operations like detach, refresh, or contains.

The detach operations:

``` java
// Will detach an entity from the managed context of `EntityManager` (useful to prevent dirty saves)
repository.detach(sampleEntity);

// Will detach all entries from the list
repository.detachAll(List.of(sampleEntity, sampleEntity2));
```

The refresh operations:

``` java
// Will refresh the entity from the database
repository.refresh(sampleEntity);

// Will refresh all passed entities from the database
repository.refreshAll(List.of(sampleEntity, sampleEntity2));
```

The contains operations:

``` java
// Will refresh the entity from the database
boolean doesContainEntity = repository.contains(sampleEntity);

// Will refresh all passed entities from the database
boolean containsAllEntities = repository.containsAll(List.of(sampleEntity, sampleEntity2));
```

You can also obtain the source `EntityManager` for a specific entity class at any point:

``` java
// This might be useful if you don't want to have to inject the EntityManager as a dependency of your class or to have to guess
// which EntityManager your class uses if you have more than one database
EntityManager entityManager = repository.getEntityManager(TestEntity.class);
```