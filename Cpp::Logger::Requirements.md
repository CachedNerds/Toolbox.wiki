# Logger Requirements
- Must be able to log a message
- Support different severity levels
- Must be able to specify a log messages destination (standard out, a file, etc)
- Must be able to filter which log messages get logged (by severity or some other criteria)
- Be able to format a log message
- Must account for thread safety
  - Must make sure there are not data races on the Loggers resources (log files, etc)

## Future Features
- Log file limits
- Log file rotations