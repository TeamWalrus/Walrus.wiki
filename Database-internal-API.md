The `DatabaseHelper` class handles interactions with the application database. It deals with `Card` objects.


# `Card` Objects

These represent a single card, and include:

* Name (editable)
* `CardData` (see [[here|Card device internal API#carddata-objects]]) (editable - through set card data dialog (TODO))
* Date acquired
* Location acquired (editable - through map UI)
* Details (editable)
* Tags (editable)
* Photo (editable)


# `DatabaseHelper`

The `DatabaseHelper` is a [ORMLite](http://ormlite.com/) wrapper around Android's [SQLite](https://www.sqlite.org/) database functionality.

An `Activity` that uses `DatabaseHelper` must do so either by:

* Extending from `OrmLiteBaseActivity<DatabaseHelper>` and using `getHelper()` to get an instance of the `DatabaseHelper`, or
* Using `OpenHelperManager` to get (and release) an instance of `DatabaseHelper`. See [here](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_4.html#Android-Basics).

The former is preferred. 

## Actions

The CRUD and associated actions are:

### Add card to database (Create)

### Find card in database (Read)

### Update card in database (Update)

### Delete card from database (Delete)

### Enumerate cards in database