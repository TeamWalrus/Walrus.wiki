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

## Actions

The CRUD and associated actions are:

### Add card to database (Create)

### Find card in database (Read)

### Update card in database (Update)

### Delete card from database (Delete)

### Enumerate cards in database