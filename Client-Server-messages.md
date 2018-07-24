Client and Server communicate by exchanging JSON messages via Web Sockets. There are several types of messages (listed in the server section). When server receives a message, it takes certain actions, usually resulting in sending a message to user(s).

Each message has an **ID** and other fields. For example, joinRoom message's ID has a value of 'joinRoom' and other fields like name, userId, role, room

## Video conferencing messages

These messages are used to establish video conference

# joinRoom

This message indicates that user wants to join a room. User must put name, userId, role and roomId. Optionally, user can add record property to the message of value true indicating that the user's stream can be recorded and saved to the file.

When server receives this message, it gets a room from RoomManager and calls room's method to add user to the room. Room will also add the UserSession to the web socket object belonging to the user.

When user is added to the room, server sends a existingParticipants message to that user with names, roles and userIds of all the users already in the room. To all the users in the room, a newParticipantArrived Message is sent with name, role and userId of the user that was added to the room.


# receiveVideoFrom

When user receives existingParticipants or newParticipantArrived message, it will create a RTCPeerConnection object for the new participant. That RTCPeerConnection object will create an offer and user will send a receiveVideoFrom message that has an userId and offer's sdp. This userId indicates the participant whose stream user wants to receive. (if the userId is same as user's id, that indicates that user wants server to create an receive-only Endpoint that will receive user's local stream).

When server receives receiveVideoFrom message, it retrieves user's UserSession from the websocket object. Server than calls UserSessions' receiveVideoFrom method. UserSession creates a WebRtcEndpoint that will process offer, generate answer and send the receiveVideoAnswer message to the user containing answer's sdp. The created WebRtcEndpoint will connect to the recv-only WebRtcEndpoint of the participant whose stream user requested.

When user receives receiveVideoAnswer, it will add answer to the RTCPeerConnection object.

# onIceCandidate

When user generates an ICE candidate it will be send in onIceCandidate message. This message contains candidate and userId. Server retrieves user's UserSession from the websocket object. Server than calls UserSessions' addCandidate method. UserSession will find the WebRtcEndpoint belonging to the userId and add candidate to it. 

When the WebRtcEndpoint generates candidate, it will be sent to user in the iceCandidate message.

# leaveRoom

When user leaves room, it sends leaveRoom message to the server. Server will remove user from room and notify other participants that the user left the room with participantLeft message containing userId of the participant that left.

## Other messages

# logIn, logOut, data

This message indicates that user logged into server but did not join a room. Server has a map of users. When user sends logIn message, user's web socket object will be added to that map. When user sends logOut (or leaveRoom), it will be removed from the map.

Purpose of this map of users is to send data messages. Idea is that user can be connected to the server and receive data messages without being in a room. This enables the server to support scenarios like peer-to-peer calls without media server. If both users are connected to the server and they know each other's userId, they can exchange offer, answer and ICE candidates and establish peer-to-peer connection without using KMS.

Other scenario could be that both users are connected to the server, and one user is in a room. That user can send an invite message to the first user that contains the roomId. Other scenarios can be implemented by using this data messages. Server does not check the message content except for the ID and userId. The payload property of the message is relayed to the user who is receiving the message.

# notifyParticipants

When user wants to send message to all participants in a room, it sends notifyParticipants message and the room will send a payload to all the users.

# changeRole

This message contains userId and newRole of a user. Server will change the role of the UserSession and notify all the participants in a room that that user's role is changed.







