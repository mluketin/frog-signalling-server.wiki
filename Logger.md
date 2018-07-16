log4js library is used for logging.

Logger class configures the library and uses logDirectory (from config) to decide where the logs will be saved.

Logger has methods for following log levels: trace, debug, info, warn, error, fatal. In each of these methods, the same method from log4js is called. (in info method in logger.js, log4js' info method is called)

Logging is configured in a way that for each day, logs are saved into separate file. For example: frog-all.2018-05-29.log