# Array Database API

The array database provides indexed array storage with full read, write, and delete capabilities.

## Base Path
`/api/v1/array-database/<databaseID>`

## Endpoints

### Get All Elements
`GET /api/v1/array-database/<databaseID>`

Returns all elements in the array.

**Response**
- Status: 200 OK
- Content-Type: application/json
- Body: Array of values

### Get Element
`GET /api/v1/array-database/<databaseID>/<index>`

Retrieves the value at a specific index.

**Response**
- Status: 200 OK - Index found
- Status: 404 Not Found - Index doesn't exist
- Body: Value as string

### Set Element
`PUT /api/v1/array-database/<databaseID>/<index>`

Sets the value at a specific index.

**Request**
- Content-Type: text/plain
- Body: Value to store (string)

**Response**
- Status: 200 OK

### Append Element
`PUT /api/v1/array-database/<databaseID>`

Adds a new element to the end of the array.

**Request**
- Content-Type: text/plain
- Body: Value to store (string)

**Response**
- Status: 200 OK

### Delete Element
`DELETE /api/v1/array-database/<databaseID>/<index>`

Removes an element at the specified index.

**Response**
- Status: 200 OK - Element deleted
- Status: 404 Not Found - Index doesn't exist 
