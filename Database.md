**Note that a key name cannot start with the "_" (underscore) character, as that is reserved for special values.**

Base Path: `/api/v1/database/<id>/[key]`

`id`: a 5-digit number that represents a database.

`key`: a string that is used to read and write to values in the database.

# GET

Read a resource and returns a response containing the information you requested. If the resource doesn't exist, the request will result in a `404 Not Found` error.

GET `/api/v1/database/<id>` will return an array of all keys in the database. (You must have master database read permission)

GET `/api/v1/database/<id>/<key>` will return the value of the key.

***

# PUT

Update the resource with data that is passed in the body payload. If there is no resource that matches the request, it will create a new resource.

PUT `/api/v1/database/<id>/<key>` will update the key with the body payload or create a new key if the key doesn't already exist.

***

# DELETE

Delete the resource. If the resource doesn't exist, the request will result in a `404 Not Found` error.

DELETE `/api/v1/database/<id>` will delete the database.

DELETE `/api/database/<id>/<key>` will delete the key from the database.

