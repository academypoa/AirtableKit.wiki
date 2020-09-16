# AirtableError

Errors thrown from the Airtable framework.

``` swift
public enum AirtableError
```

## Inheritance

`Equatable`, `Error`, `LocalizedError`

## Enumeration Cases

### `missingRequiredFields`

Some of the required fields that should be present on the response are missing.

``` swift
case missingRequiredFields(:​ String)
```

### `invalidParameters`

The provided parameters can't be used to perform the requested operation.

``` swift
case invalidParameters(operation:​ String, parameters:​ [Any])
```

### `badRequest`

Invalid request (not a valid JSON payload).

``` swift
case badRequest
```

> 

### `unauthorized`

Trying to access a protected resource with an invalid API key (or without an API key).

``` swift
case unauthorized
```

### `paymentRequired`

Quota exceeded for the account related to the API key.

``` swift
case paymentRequired
```

### `forbidden`

Your API key doesn't have access to the requested resource or to perform the requested action.

``` swift
case forbidden
```

### `notFound`

The resource (table, record, attachment) doesn't exist.

``` swift
case notFound
```

### `requestEntityTooLarge`

The payload sent was bigger than what the Airtable API supports.

``` swift
case requestEntityTooLarge
```

### `unprocessableEntity`

The data sent is invalid (e.g. fails validations present on the base).

``` swift
case unprocessableEntity
```

You shouldn't retry the request without modifications to the payload.

### `http`

Another HTTP error. See the associated `HTTPURLResponse` and `Data` payload for more info.

``` swift
case http(httpResponse:​ HTTPURLResponse, data:​ Data)
```

### `invalidResponse`

The response received is not a valid JSON.

``` swift
case invalidResponse(:​ Data)
```

### `deleteOperationFailed`

Delete operation did not complete sucessfully for the record id

``` swift
case deleteOperationFailed(:​ String)
```

### `network`

Network error. See the associated `URLError` for more info.

``` swift
case network(:​ URLError)
```

### `unknown`

Unknown error.

``` swift
case unknown(:​ Error?)
```

## Properties

### `localizedDescription`

``` swift
var localizedDescription:​ String
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ AirtableError, rhs:​ AirtableError) -> Bool
```
