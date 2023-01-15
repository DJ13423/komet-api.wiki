Base Path: `/api/broadcast/`

All requests must include the authorization header providing the token.


```json
{
  "authorization": "<token>"
}
```

***


# GET
Read a resource and returns a response containing the information you requested.
GET `/api/broadcast/<id>/count` will return the number of connections to the room.

***

# WebSocket
Send and receive data from the server.
WebSocket `/api/broadcast/<id>`

***

# POST
Create a new resource using the data defined in the body payload.
POST `/api/broadcast/new` will create a new room and return the id for the new room.
You may include settings for the room in the body payload of the request.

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
