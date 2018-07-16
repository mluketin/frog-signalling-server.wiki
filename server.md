The server.js contains functionality that enables client to connect to the server and exchange messages with the server.

## HTTP or HTTPS

The server.js will start http or https server depending on the asUri (in config). If the https server is started, you must provide additional options object to the https server object. That options object contains certificates for the SSL. From the http/https server, WebSocket server is created.

Note: web application clients will be on HTTPS and won't be able to establish web socket connection to unsecured server, so if you use http URL, web socket server won't be secure and browser will refuse to connect. Http can only be used when clients access the signalling server via a secured proxy. (clients connect with wss connection to the proxy and proxy uses unsecured connection to the signalling server).

## Client-Server messages

The communication between clients and server is via web sockets and JSON messages. Server has defined several types of messages that clients can send. All the messages are described in separate Wiki page, and this page contains only a list of the message types.
Messages for establishing video conferencing are:
* joinRoom
* receiveVideoFrom
* onIceCandidate
* leaveRoom

Other messages:
* logIn
* logOut
* data
* info
* changeRole
* notifyParticipants
* reloadStreamFrom
* roomId

## Local fields

The server.js contains a server object (http/https), wss (WebSocket Server), kurentoClient, roomManager, registry (userRegistry) and a map of users.

The roomManager keeps track of all the rooms on the server and is described in the separate Wiki page.
The registry (or better to say userRegistry) keeps track of all the userSessions (users) that are connected to the server.
Users are added to the registry after joining a room.

Map of users is used to enable users to exchange messages without being in a room. Messages 'logIn'/'logOut' add/remove user from the map, and message of type 'data' exchanges messages between users by using the map of users.

KurentoClient is used to communicate with the KMS. It abstracts the actual communication. It is used to create MediaPipelines, WebRtcEndpoints and RecorderEndpoints.

## Getting the KurentoClient

At the end of the server.js file there is a method for getting the KurentoClient. A callback function is called after creating the client. In that callback function we create a RoomManager and start the server. The RoomManager gets the client, because each Room contains a MediaPipeline object (which is used to create WebRtcEndpoints).
