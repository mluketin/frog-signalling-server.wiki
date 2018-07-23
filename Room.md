Room class represents a room where participants talk to each other.


## Local fields

Each room has:
* unique id
* map of participants
* media pipeline (used to create WebRtcEndpoints)

## Adding user to a room

Adding user to room includes creating a UserSession object for the user and registering that UserSession object in the userRegistry. (If user is already in the room, we remove the user.)

Steps:
1. Create a new UserSession object (new participant)
2. Register the UserSession object in registry
3. Set the UserSession object in the user's websocket
4. Send a message to each participant in a room with the new participant's information (name, id, role)
5. Send a message to the new participant with information about existing participants (names, ids, roles)
6. Add new participant to the map of participants and return it

## Removing user from a room

We need to:
* remove the user (UserSession object) from the map of participants
* close streams associated with that participant from other participants in the room
* notify other participants in a room that the participant left the room
* close the participant (UserSession object)

## Notifying all participants

Room offers a method for sending a message to all participants. One participant sends message to all participants (participant that sent the message will also receive it)

## Closing the room

Closing the room involves closing (disposing of) all the UserSessions (participants) in a room and releasing a media pipeline.
