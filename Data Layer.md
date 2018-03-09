# Data Layer

[[https://github.com/BBKbeam/mtRooms/blob/master/docs/uml/architecture/data_layer.png|alt=Data Layer]]

The data layer, `mtRooms.db`, provides all I/O access to the database file for the rest of the application.


## Database (SQLite wrapper)

`mtRooms.db.database.Database.java`

The `Database` component serves as an access wrapper for the SQLite engine, the table builder and checker components.

Queries that are expected to return data can be passed using `Database.pull(String query)` 


Table data from queries are placed in a [`ObjectTable`](#) datastructure.

Queries that do not fetch data can use `Database.push(String query)` instead.


## Database builder and checker

`mtRooms.db.database.DatabaseBuilder` contains hard coded SQLite queries to create all the required table for mtRooms.

`mtRooms.db.database.DatabaseChecker` contains individual checking methods for the required tables and their expected columns.

## Session Tracker

The session tracker keeps session IDs that have been cleared for data access. This component is used by the `ReservationDbAccess` and `UserAccDbAccess` components during calls to their `push(..)` and `pull(..)` methods to make sure data access is valid.

## ReservationDbAccess

//TODO

## UserAccDbAccess

//TODO

## DbSystemBootstrap

//TODO

## Exceptions thrown by layer

| Exception | reason |
|-----------|--------|
| `DbQueryException`          | Problem encountered whilst processing a query |
| `SessionException`          | Opening a new session with an already tracked ID |
| `SessionExpiredException`   | Session has expired. | 
| `SessionInvalidException`   | Session doesn't exist in the tracker.  |
| `SessionCorruptedException` | Given session expiry does not match expiry in tracker |
| `DbBootstrapException`      | Error has occured during bootstrapping |
