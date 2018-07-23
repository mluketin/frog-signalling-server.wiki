UserSession represents a participant/user/client that is in a room. UserSession objects are created by the Room and registered in the registry.

UserSession has several properties:
* name - participant's name
* id - participant's id
* ws - participant's web socket connection 
* role - participant's role
* pipeline - MediaPipeline - used when creating WebRtcEndpoints and RecorderEndpoint
* roomName 
* outgoingEndpoint - this is a WebRtcEndpoint object which receives stream from the participant's web client
* incomingEndpoints - these are WebRtcEndpoint objects which send other participants' streams to the participant's web client
* recordingEndpoint - this is a RecorderEndpoint object used to record the outgoingEndpoint's stream to the file

UserSession sets outgoingEndpoint in the constructor. This creates the outgoing WebRtcEndpoint which will receive participants own stream. (from the participant's web client to the media server)

When UserSession receives offer or ICE candidate from a participant, it finds the WebRtcEndpoint that represents that participant and adds offer/candidate.

Closing the user session requires releasing the endpoints (both incoming and outgoing).

UserSession has a method for changing a participant's role. For example, we have a webinar mode - situation where one participant (teacher) is streaming to N participants (students). If the teacher wants to give "a microphone" to a student, the teacher will send a message that will change a student's role from watcher to presenter. Student's user session will have to set up outgoing endpoint. (if the participant's role is changed from presenter to watcher, outgoing media has to be released, and all other user sessions has to cancel video from that user session).

