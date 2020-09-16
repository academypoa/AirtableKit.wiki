# Airtable

Client used to manipulate an Airtable base.

``` swift
public final class Airtable
```

This is the facade of the library, used to create, modify and get records and attachments from an Airtable base.

## Initializers

### `init(baseID:​apiKey:​)`

Initializes the client to work on a base using the specified API key.

``` swift
public init(baseID:​ String, apiKey:​ String)
```

#### Parameters

  - baseID:​ - baseID:​ The ID of the base manipulated by the client.
  - apiKey:​ - apiKey:​ The API key of the user manipulating the base.

## Properties

### `baseID`

ID of the base manipulated by the client.

``` swift
let baseID:​ String
```

### `apiKey`

API key of the user manipulating the base.

``` swift
let apiKey:​ String
```

## Methods

### `list(tableName:​fields:​)`

Lists all records in a table.

``` swift
public func list(tableName:​ String, fields:​ [String] = []) -> AnyPublisher<[Record], AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name of the table to list records from.
  - fields:​ - fields:​ Names of the fields that should be included in the response.

### `get(tableName:​recordID:​)`

Gets a single record in a table.

``` swift
public func get(tableName:​ String, recordID:​ String) -> AnyPublisher<Record, AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the record is.
  - recordID:​ - recordID:​ The ID of the record to be fetched.

### `create(tableName:​record:​)`

Creates a record on a table.

``` swift
public func create(tableName:​ String, record:​ Record) -> AnyPublisher<Record, AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the record is.
  - record:​ - record:​ The record to be created. The record should have `id == nil`.

### `create(tableName:​records:​)`

Creates multiple records on a table.

``` swift
public func create(tableName:​ String, records:​ [Record]) -> AnyPublisher<[Record], AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name  of the table where the record is.
  - records:​ - records:​ The records to be created. All records should have `id == nil`.

### `update(tableName:​record:​replacesEntireRecord:​)`

Updates a record.

``` swift
public func update(tableName:​ String, record:​ Record, replacesEntireRecord:​ Bool = false) -> AnyPublisher<Record, AirtableError>
```

If `replacesEntireRecord == false` (the default), only the fields specified by the record are overwritten (like a `PATCH`); else, all fields are
overwritten and fields not present on the record are emptied on Airtable (like a `PUT`).

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the record is.
  - record:​ - record:​ The record to be updated. The `id` property **must not** be `nil`.
  - replacesEntireRecord:​ - replacesEntireRecord:​ Indicates whether the operation should replace the entire record or just updates the appropriate fields

### `update(tableName:​records:​replacesEntireRecords:​)`

Updates multiple records.

``` swift
public func update(tableName:​ String, records:​ [Record], replacesEntireRecords:​ Bool = false) -> AnyPublisher<[Record], AirtableError>
```

If `replacesEntireRecord == false` (the default), only the fields specified by each record is overwritten (like a `PATCH`); else, all fields are
overwritten and fields not present on each record is emptied on Airtable (like a `PUT`).

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the record is.
  - records:​ - records:​ The records to be updated.
  - replacesEntireRecord:​ - replacesEntireRecord:​ Indicates whether the operation should replace the entire record or just update the appropriate fields.

### `delete(tableName:​recordID:​)`

Deletes a record from a table.

``` swift
public func delete(tableName:​ String, recordID:​ String) -> AnyPublisher<Record, AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the record is
  - recordID:​ - recordID:​ The id of the record to delete.

#### Returns

A publisher with either the record which was deleted or an error

### `delete(tableName:​recordIDs:​)`

Deletes multiple records by their ID.

``` swift
public func delete(tableName:​ String, recordIDs:​ [String]) -> AnyPublisher<[Record], AirtableError>
```

#### Parameters

  - tableName:​ - tableName:​ Name of the table where the records are.
  - recordIDs:​ - recordIDs:​ IDs of the records to be deleted.
