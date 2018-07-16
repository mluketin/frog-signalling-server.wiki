RoomManager is used to keep track of rooms:
* get a room (room will be created if it does not exist)
* remove a room
* check if a room exists

## Local fields

Room manager has:
* rooms = {} (map of rooms)
* roomInCreation = {} (a map that keeps track if room is currently being created)
* kurentoClient (kurento client object for creating media pipeline)

## getRoom(id)

Creating a room takes time because KurentoClient must create a MediaPipeline for the room. When room is requested for the first time, roomInCreation for the roomId is set to true. While the room is being created, all other clients requesting the room will wait for small amount of time and then try to get a room again.

## removeRoom(room)

Deletes the room from the map of rooms and roomsInCreation. Closes the room.


