**Note that a key name cannot start with the "_" (underscore) character, as that is reserved for special values.**

Base Path: `/api/database/<id>/[key]`

`id`: a 5-digit number that represents a database.

`key`: a string that is used to read and write to values in the database.

***

All requests must include the `authorization` header providing the token:

```json
{ "authorization": "<token>" }
```

***

# GET

Read a resource and returns a response containing the information you requested. If the resource doesn't exist, the request will result in a `404 Not Found` error.

GET `/api/database` will return an array of all databases the token has read access too.

GET `/api/database/<id>` will return an array of all keys in the database. (You must have master database read permission)

GET `/api/database/<id>/<key>` will return the value of the key.

***

# PUT

Update the resource with data that is passed in the body payload. If there is no resource that matches the request, it will create a new resource.

PUT `/api/database/<id>/<key>` will update the key with the body payload or create a new key if the key doesn't already exist.

***

# DELETE

Delete the resource. If the resource doesn't exist, the request will result in a `404 Not Found` error.

DELETE `/api/database/<id>` will delete the database.

DELETE `/api/database/<id>/<key>` will delete the key from the database.

***

# POST

Create a new resource using the data defined in the body payload. If the resource already exists, the request will result in a `409 Conflict` error.

**Note: It is recommended to use [PUT](#put) for key creation, because if the key already exists the request will result in a `409 Conflict` error.**

POST `/api/database/<id>/<key>` will create a new key with the value being the data provided in the body payload.

POST `/api/database/<id>/<key>` will create a new key with the value being the data provided in the body payload.

POST `/api/database/new` will create a new database and return the id.

***
