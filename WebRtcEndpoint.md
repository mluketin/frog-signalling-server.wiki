This class is a wrapper around the Kurento's WebRtcEndpoint.

The main purpose of this class is to isolate the synchronization of processing offer, answer and ICE candidates. ICE candidates must be added to the Kurento's WebRtcEndpoint only after the answer is generated. This wrapper contains a collection of ICE candidates which will be added to the WebRtcEndpoint once the answer is generated (processing offer in Kurento's WebRtcEndpoint generates an answer object)

It has 
* name, id and pipeline properties that belong to the participant represented by the endpoint.
* onEvent callback is called when sdp message or an ICE candidate is generated (UserSession will use sendMessage method for onEvent)
* onCreated callback is called when media pipeline creates an WebRtcEndpoint

Processing offer contains onComplete event which sends the webRtcEndpoint. This is used in the UserSession to connect outgoing endpoints with incoming endpoints. (and for logging)

When candidate is added, offerProcessed variable will be checked. If the offer is processed, candidate is added to the webRtcEndpoint. Otherwise it is pushed to the remoteCandidates array.

