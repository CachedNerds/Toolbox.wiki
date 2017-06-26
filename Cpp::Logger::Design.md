# Logger Design
## Organization
### Modules
```
Toolbox
{
 Log
 {
  Logger,
  Sink,
  Severity
  {
   Level
  }
 }
}
```
## Severity
### Levels
- Trace
- Debug
- Info
- Warning
- Error
- Fatal
## Log Message Destination
- Must be wrapped to control use of log resource
- Must be a type of resource that is supported
- Can create a Sink interface for defining different types of Sinks
- Must be thread safe
- Can define the << operator for sending data
- Must be responsible for the lifecycle of the resource