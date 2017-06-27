# Logger Design
## Organization
### Modules
```
Toolbox {
  Log {
    Logger,
    Sinks {
      Sink,
      Sync {
        StdOutSink
      }
    },
    Severity {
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
A Sink represents an output resource that the Logger will use to log messages to.
### Interface
```Cpp
void output (const std::string & message);
```

## Logger
The Logger object provides the interface for logging messages within your application.  It supports logging messages of a varying severity level, filtering, formatting, and specifying the log message Sink.
### Interface
```Cpp
void log (const Severity::Level & level, const std::string & message);
void setThreshold (const Severity::Level & threshold);
```