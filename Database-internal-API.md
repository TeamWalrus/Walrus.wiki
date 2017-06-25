The `DatabaseHelper` class handles interactions with the application database. It deals with `Card` objects.


# `Card` Objects

These represent a single card, and include:

* ID (used for database purposes)
* Name (editable)
* `CardData` (see [[here|Card device internal API#carddata-objects]]) (editable - through set card data dialog (TODO))
* Date created
* Location acquired (editable - through map UI) (TODO)
* Details (editable)
* Tags (editable) (TODO)
* Photo (editable) (TODO)


# `DatabaseHelper`

The `DatabaseHelper` is a [ORMLite](http://ormlite.com/) wrapper around Android's [SQLite](https://www.sqlite.org/) database functionality.

An `Activity` that uses `DatabaseHelper` must do so either by:

* Extending from `OrmLiteBaseActivity<DatabaseHelper>` and using `getHelper()` to get an instance of the `DatabaseHelper`, or
* Using `OpenHelperManager` to get (and release) an instance of `DatabaseHelper`. See [here](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_4.html#Android-Basics).

The former is preferred. 

## Actions
[CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) and associated actions are supported through the [Data Access Objects (DAOs)](https://en.wikipedia.org/wiki/Data_access_object) the `DatabaseHelper` exposes. ORMLite has [summary](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_2.html#DAO-Usage) and [complete](http://ormlite.com/javadoc/ormlite-core/index.html?com/j256/ormlite/dao/Dao.html) documentation on the use of ORMLite DAOs.

To make this more concrete, here's a summary of `Card` object specific usage through its DAO (given by `getCardDao`):

### Add card to database (Create)

```java
Card card = /* ... */;
try {
    getHelper().getCardDao().create(card);
    // After this call, card.id is valid
} catch (SQLException e) {
    // Handle failure
}
```

### Find card in database (Read)

```java
try {
    Card card = getHelper().getCardDao().queryForId(123);
    if (card == null) {
        // Handle card not found
    }
} catch (SQLException e) {
    // Handle failure
}
```

### Update card in database (Update)

```java
Card card = /* ... */;
try {
    getHelper().getCardDao().update(card);
} catch (SQLException e) {
    // Handle failure
}
```

### Delete card from database (Delete)

```java
Card card = /* ... */;
try {
    getHelper().getCardDao().delete(card);
} catch (SQLException e) {
    // Handle failure
}
```

### Enumerate cards in database

Taking the important caveat given in the [ORMLite documentation](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_2.html#DAO-Usage) about not exiting while iterating over a DAO in mind, we can do the following (ugh):
 
```java
CloseableWrappedIterable<Card> wrappedIterable = null;
try {
    wrappedIterable = getHelper().getCardDao().getWrappedIterable();
    for (Card card : wrappedIterable) {
        // ...
    }
} catch (SQLException e) {

} finally {
    try {
        if (wrappedIterable != null)
            wrappedIterable.close();
    } catch (IOException e) {
    }
}
```

### Get count of cards in database

```java
try {
    long count = getHelper().getCardDao().countOf();
} catch (SQLException e) {
    // Handle failure
}
```