# SpecificationUtils

`SpecificationUtils` contains methods to generate `Specification` objects for a few operations.

<br>

## Match general values

You can match a value where it's either the value your pass or null in the database:

``` java
// We pass the value of the param to search and the field of the entity to match
// This will match any registry with the name as null or with the value of "nameValueToMatch"
Specification<TestEntity> spec = SpecificationUtils.matchNullableValue("nameValueToMatch", "name");
```

You can also match exact values in the database:

``` java
// We pass the value of the param to search and the field of the entity to match
// If you pass a null value it will only match null values in the database
Specification<TestEntity> spec = SpecificationUtils.matchExactValue("nameValueToMatch", "name");
```

You can also match null values:

``` java
// You would pass the field name of the entity to match the registries that have it with null value
Specification<TestEntity> spec = SpecificationUtils.matchIfNull("name");

// The same but for not null values
spec = SpecificationUtils.matchIfNotNull("name");
```

You can also match a range of values that the searched value must be within:

``` java
// You would pass the field name of the entity to match the registries that have it with null value
Specification<TestEntity> spec = SpecificationUtils.matchValueIn(List.of("Laura", "Eduardo"), "name");
```

<br>

## Match booleans

You can match boolean values

``` java
// We pass the name of the field of the entity to match if true
Specification<TestEntity> spec = SpecificationUtils.matchIfTrue("parameterName");

// We can also match false values
spec = SpecificationUtils.matchIfFalse("parameterName");

// Or we can match both null and false values
spec = SpecificationUtils.matchIfNullOrFalse("parameterName");
```

You can also pass your own boolean to match exactly:

``` java
// We pass the name of the field of the entity to match if true
// This will match it if it's true, or will match null or false values if it's false or null
Specification<TestEntity> spec = SpecificationUtils.matchBooleanValue(true, "parameterName");
```

<br>

## Match greater or lesser than

You can match dates or numbers greater than the one in the database:

``` java
// You can pass objects of type Date, LocalTime, LocalDate, LocalDateTime, OffsetTime and OffsetDateTime
Specification<TestEntity> spec = SpecificationUtils.matchGreaterDateThan(LocalDateTime.now(), "createdAt");

// You can also compare numbers of any type
spec = SpecificationUtils.matchGreaterNumberThan(1L, "id");
```

You can match dates or numbers greater or equal to the one in the database:

``` java
// You can pass objects of type Date, LocalTime, LocalDate, LocalDateTime, OffsetTime and OffsetDateTime
Specification<TestEntity> spec = SpecificationUtils.matchGreaterOrEqualDateThan(LocalDateTime.now(), "createdAt");

// You can also compare numbers of any type
spec = SpecificationUtils.matchGreaterOrEqualNumberThan(1L, "id");
```

You can also match dates or numbers lesser than the one in the database:

``` java
// You can pass objects of type Date, LocalTime, LocalDate, LocalDateTime, OffsetTime and OffsetDateTime
Specification<TestEntity> spec = SpecificationUtils.matchLesserDateThan(LocalDateTime.now(), "createdAt");

// You can also compare numbers of any type
spec = SpecificationUtils.matchLesserNumberThan(20L, "id");
```

You can also match dates or numbers lesser or equal than the one in the database:

``` java
// You can pass objects of type Date, LocalTime, LocalDate, LocalDateTime, OffsetTime and OffsetDateTime
Specification<TestEntity> spec = SpecificationUtils.matchLesserOrEqualDateThan(LocalDateTime.now(), "createdAt");

// You can also compare numbers of any type
spec = SpecificationUtils.matchLesserOrEqualNumberThan(1L, "id");
```

<br>

## Match between

You can match dates and numbers between a range of values

``` java
// You can pass objects of type Date, LocalTime, LocalDate, LocalDateTime, OffsetTime and OffsetDateTime
Specification<TestEntity> spec = SpecificationUtils.matchDateBetween(LocalDateTime.of(2020, 1, 1), LocalDateTime.of(2022, 1, 1), "createdAt");

// You can also compare numbers of any type
spec = SpecificationUtils.matchNumberBetween(1L, 20L, "id");
```

<br>

## Match LIKE

You can match string values with a `LIKE` clause:

``` java
// This matches the value of a string as-is, so if you don't pass the %'s, it will try to match the string as-is, as a raw LIKE would operate
Specification<TestEntity> spec = SpecificationUtils.matchStringRawLike("example", "description");

// If you don't want to have to surround your string with %'s you can use the non-raw version instead, which already does this for you
spec = SpecificationUtils.matchStringLike("example", "description");
```

You can also match the inverse of a `LIKE` clause:

``` java
// This matches the value of a string as-is, so if you don't pass the %'s, it will try to match the string as-is, as a raw LIKE would operate
Specification<TestEntity> spec = SpecificationUtils.matchStringRawNotLike("example", "description");

// If you don't want to have to surround your string with %'s you can use the non-raw version instead, which already does this for you
spec = SpecificationUtils.matchStringNotLike("example", "description");
```

It's also possible to perform the same operations but case insensitive, but it's recommended to create lowercase index for the columns we will search, since this method only casts a `.toLowerCase()` on both sides of the check:

``` java
Specification<TestEntity> spec = SpecificationUtils.matchStringRawLikeCaseInsensitive("example", "description");
spec = SpecificationUtils.matchStringLikeCaseInsensitive("example", "description");
spec = SpecificationUtils.matchStringRawNotLikeCaseInsensitive("example", "description");
spec = SpecificationUtils.matchStringNotLikeCaseInsensitive("example", "description");
```

## Create easily chainable specifications

You can create empty specifications so that you can chain others to it:

``` java
Specification<TestEntity> spec = SpecificationUtils.createEmptySpec();
...
Specification<TestEntity> otherSpec = spec.and(yetAnotherSpec).and(yesThisIsAnotherOne);
```

You can also use the methods to join multiple specifications if you don't want to be calculating if each of the specifications will be null.


``` java
// These will join all specifications using "and", but only those that are not null. If all of them were null it will return null.
Specification<TestEntity> spec = SpecificationUtils.joinSpecsUsingAnd(someSpec, () -> null, () -> anActualValidSpecification);

// The same but for "or"
spec = SpecificationUtils.joinSpecsUsingOr(someSpec, () -> null, () -> anActualValidSpecification);
```