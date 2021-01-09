ILogger is injected into your controllers, services... 
```
public interface ILogger
{
   Request Request { get; }
   void LogEvent(string name, string value, EventCategory category);
   void LogException(Exception ex);
}
```
To log events, exceptions:
```
logger.LogEvent("REQEUST", "START", EventCategory.Information);
logger.LogException(ex);
```
