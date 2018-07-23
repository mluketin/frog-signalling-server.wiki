This class is a wrapper around Kurento's RecorderEndpoint.
It has a name, id, room, pipeline properties equal to the UserSession that created an instance of a RecorderEndpoint.

When recorderEndpoint is created, it will be returned in onCreated callback (this is used in the UserSession to connect the returned recorderEndpoint with the WebRtcEndpoint).



