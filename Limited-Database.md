# Limited Database API

The limited database provides write-once key-value storage where values cannot be modified after initial creation.

## Base Path
`/api/v1/limited-database/<databaseID>`

## Endpoints

### Get All Keys
`GET /api/v1/limited-database/<databaseID>`

Returns all keys in the specified database.

**Response**
- Status: 200 OK
- Content-Type: application/json
- Body: Object containing key-value pairs

### Get Value
`GET /api/v1/limited-database/<databaseID>/<key>`

Retrieves the value for a specific key.

**Response**
- Status: 200 OK - Key found
- Body: Value as string

### Set Value
`PUT /api/v1/limited-database/<databaseID>/<key>`

Creates a key-value pair. Will fail if the key already exists.

**Request**
- Content-Type: text/plain
- Body: Value to store (string)

**Response**
- Status: 200 OK - Value stored
- Status: 401 Unauthorized - Key already exists

Reference Implementation: 
