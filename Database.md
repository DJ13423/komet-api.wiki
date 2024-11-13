# Database API

The standard database provides key-value storage with full read, write, and delete capabilities.

## Endpoints

Base Path: `/api/v1/database/<databaseID>`

### GET `/<databaseID>`

Returns all keys in the database.

**Response**: Array of strings (keys)

### GET `/<databaseID>/<key>`

Retrieves the value for a specific key.

**Response**: 
- 200: Value as string
- 404: Key not found

### PUT `/<databaseID>/<key>`

Creates or updates a key-value pair.

**Request Body**: Value to store (string)
**Response**: 200 on success

### DELETE `/<databaseID>/<key>`

Deletes a key-value pair.

**Response**:
- 200: Successfully deleted
- 404: Key not found

## JavaScript Example

