# Logger Design
## Organization
### Modules
```
Toolbox
{
 Log
 {
  Logger,
  Sinks
  {
   Sink,
   SyncStdOutSink
  },
  Severity
  {
   Level
  }
 }
}
```
## Severity
### Levels
A logging severity Level is an enumeration with the following values:
- Trace
- Debug
- Info
- Warning
- Error
- Fatal

## Sinks
A Sink represents an output resource that the Logger will use to log messages to.  It provides the following interface:
```Cpp
void output (const std::string & value);
```

## Logger
The Logger object provides the interface for logging messages within your application.  It supports logging messages of a varying severity level, filtering, formatting, and specifying the log message Sink.