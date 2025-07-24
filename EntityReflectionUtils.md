# Entity reflection

This class allows you to use reflection to get information about an entity of your model.

<br>

## Class reflection methods

`EntityReflectionUtils` contains some class reflection methods that you may find in other reflection utilities. These are general reflection methods that don't specifically aim for entity objects, but can be used for any type of object.

You can get the field of an object by passing the name of the field to get.

``` java
// Here we initialize an object with a "name" field, and pass it a sample value
TestEntity entity = new TestEntity();
entity.setName("sampleNameField");

// Here we get the value of the field "name", which should be "sampleNameField"
String entityName = EntityReflectionUtils.getField(entity, "name");
```

You can also get a reference to all the fields of a class

``` java
List<Field> classFields = EntityReflectionUtils.getClassFields(TestEntity.class);
```

... or only get the Field reference of one:

``` java
Field nameField = EntityReflectionUtils.getClassField(TestEntity.class, "name");
```

You can also set the value of a field:

``` java
EntityReflectionUtils.setField(entity, "name", "sampleNameField");
```

<br>

## Entity reflection methods

These methods are aimed to use reflection on entity objects, since they try to get annotations or field naming strategies common on these kind of objects.

You can get the entity table name specified in an entity class:

``` java
// This would return the table name in the @Table annotation, or otherwise the entity class name if the name was not set there.
String tableName = EntityReflectionUtils.getEntityTable(entity);
```

You can also get the sequence name of an entity if it had one:

``` java
// You would pass the class along with the field to check that is annotated with @GeneratedValue
String sequenceName = EntityReflectionUtils.getEntitySequenceName(TestEntity.class, "id");
```

You can get the entity fields of an entity:

``` java
// This would return a list of the columns in a EntityField object for each field.
List<EntityField> entityFields = EntityReflectionUtils.getEntityColumns(entity);

// EntityField objects contain the following data
public class EntityField {
    private String fieldName; // Name of the field in java
    private String columnName; // Name of the column in the database
    private boolean isId; // If it's an id or part of it
    private boolean isGeneratedValue; // If it's annotated with some sort of @GeneratedValue
    private Object value; // The actual value of the field
}
```

In the same way you can get the columns of a list of entities:

``` java
// This would return a list of lists with the columns of each entity of the passed list.
List<List<EntityField>> entityFields = EntityReflectionUtils.getEntityListColumns(List.of(entity, anotherEntity));
```

You can also get the primary key fields of an object, which will get them even if it uses an embedded key or a composite id:

``` java
// The PrimaryKeyFields object contains information about the primary keys that it finds
PrimaryKeyFields idFields = EntityReflectionUtils.getPrimaryKeyFields(TestEntity.class);

// This would be the information held by the object of PrimaryKeyFields
public class PrimaryKeyFields {
    private List<Field> fields; // List of fields found
    private boolean isEmbeddedId; // If the id was an embedded id (not a composite id annotated with @IdClass)
    private Class<?> embeddedIdClass; // The embedded id class of the id
    private String embeddedIdFieldName; // If it was an embedded id, the name of the embedded id field
}
```

You can also generate the primary key of an entity:

``` java
// This method will return the id, be it the embeddedId, or a single field. 
// If it has a composite id that is not an embeddedId it will try to invoke the constructor of the @IdClass specified to construct it.
Long id = EntityReflectionUtils.getPrimaryKey(entity);
```

You can also get the id fields of an entity as `EntityField` objects:

``` java
List<EntityField> idFields = EntityReflectionUtils.getIdFieldsFromEntity(entity);
```

It's also possible to get the id fields from an id object:

``` java
// In this case it wouldn't make much sense, since it's a single attribute id
List<EntityField> idFields = EntityReflectionUtils.getFieldsFromIdClass(1L, TestEntity.class);

// It would make more sense on composite id entities, or entities with embedded ids
List<EntityField> idFields = EntityReflectionUtils.getFieldsFromIdClass(compositeEntityId, TestCompositeIdEntity.class);
```

You can also try to resolve the column name in the database for a field:

``` java
// The name will be resolved checking in the @Column annotation first, otherwise it will convert camelCase to snake_case of the field name in the entity.
Field nameField = EntityReflectionUtils.getClassField(TestEntity.class, "name");
String nameColumn = EntityReflectionUtils.resolveFieldColumnName(nameField);
```

