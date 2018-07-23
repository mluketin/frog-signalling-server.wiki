Config is used to configure certain parts of the signalling server.

config.js exports an object with several properties:
* asUri - application server uri (format: http://localhost:8080/ or https://localhost:443/)
* asUriPath - path after the port that is used by the web socket server
* kmsUri - Uri for the KMS server
* recordingspath - path on the media server's machine where the recordings are saved
* httpsOptions - paths to the SSL certificates that HTTPS server will use (if asUri is https)
* logDirectory - path on the signalling server's machine where the signalling server logs will be saved