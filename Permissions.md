Access permissions for a token.

To access permissions for a token, you must access it from the master account of the token, as sub-tokens can't access other sub-tokens.

Database Base Path: `/api/permissions/database/<id>/key/[key]`

Broadcast Base Path: `/api/permissions/broadcast/<id>`

***

All requests must include the `authorization` header providing the token.

```json
{
  "authorization": "<token>"
}
```

***

All requests must include the `tokenToCheck` query in the URL providing the token that is being checked.

```
https://example.com/api/permissions/database/new?tokenToCheck=<token>
```

***

A `PermissionData` object is formatted like this.

```json
{
  "read": true
  "write": true
}
```

***


# GET
Read a resource and returns a response containing the information you requested.

GET `/api/permissions/database/<id>/key/<key>` returns a PermissionData object that represents the tokens permission for this key

GET `/api/permissions/database/<id>` returns a PermissionData object that represents the tokens permission for full access to the specified database.

GET `/api/permissions/database/new` returns a PermissionData object that represents the tokens permission to create a new database. Read will always be false.

GET `/api/permissions/broadcast/<id>` returns a PermissionData object that represents the tokens permission for broadcasting to the specified room.

***

# POST
Create a new resource using the data defined in the body payload.

POST `/api/permissions/database/<id>/key/<key>`

POST `/api/permissions/database/<id>`

POST `/api/permissions/database/new`

POST `/api/permissions/database`

***

# PUT
Update the resource with data that is passed in the body payload. If there is no resource that matches the request, it will create a new resource.

PUT `/api/permissions/database/<id>/key/<key>`

PUT `/api/permissions/database/<id>`

PUT `/api/permissions/database`

***

# DELETE
Delete the resource.

DELETE `/api/permissions/database/<id>/key/<key>`

DELETE `/api/permissions/database/<id>`

DELETE `/api/permissions/database/new`

DELETE `/api/permissions/database`

***

# PATCH
Modify only the part of the resource that is passed in the body payload.

PATCH `/api/permissions/database/<id>/key/<key>`

PATCH `/api/permissions/database/<id>`

PATCH `/api/permissions/database/new`

PATCH `/api/permissions/database`

***
