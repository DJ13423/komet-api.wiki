Base Path: `/api/v1/broadcast/`


***

# WebSocket Connection

Send and receive data from the server.

Sent data to WebSocket `/api/v1/broadcast/<id>` will be forwarded to all WebSocket connections in the room (including yourself).

Received data from WebSocket `/api/v1/broadcast/<id>` is data that was broadcasted from a connected WebSocket in the room.

***


# GET

Read a resource and returns a response containing the information you requested.

GET `/api/v1/broadcast/<id>/count` will return the number of connections to the room.
