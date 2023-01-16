Access permissions for a token.

Database Base Path: `/api/permissions/database/<id>/key/[key]`

Broadcast Base Path: `/api/permissions/broadcast/<id>`

***

All requests must include the authorization header providing the token.

```json
{
  "authorization": "<token>"
}
```

***

Data is formatted like this.

```json
{
  "read": true
  "write": true
}
```

***


# GET
Read a resource and returns a response containing the information you requested.

GET `/api/permissions/database/<id>/key/<key>`

***

# POST
Create a new resource using the data defined in the body payload.

***

# PUT
Update the resource with data that is passed in the body payload. If there is no resource that matches the request, it will create a new resource.

***

# DELETE
Delete the resource.

***

# PATCH
Modify only the part of the resource that is passed in the body payload.

***
