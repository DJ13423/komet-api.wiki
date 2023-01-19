Base Path: `/api/broadcast/`

All requests must include the `authorization` header providing the token.


```json
{
  "authorization": "<token>"
}
```

***

# WebSocket Connection

Send and receive data from the server.

Sent data to WebSocket `/api/broadcast/<id>` will be forwarded to all WebSocket connections in the room (including yourself).

Received data from WebSocket `/api/broadcast/<id>` is data that was broadcasted from a connected WebSocket in the room.

***


# GET

Read a resource and returns a response containing the information you requested.

GET `/api/broadcast/<id>/count` will return the number of connections to the room.

***

# POST

Create a new resource using the data defined in the body payload.

POST `/api/broadcast/new` will create a new room and return the id for the new room.

***

# DELETE

Delete the resource.

DELETE `/api/broadcast/<id>` will disconnect all connected WebSockets and delete the room.

***