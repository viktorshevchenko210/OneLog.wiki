ILogger is injected into your controllers, services... 
```
public interface ILogger
{
   ConcurrentDictionary<Guid,Request> Requests { get; }
   void LogEvent(string name, string value, EventCategory category);
   void LogException(Exception ex);
}
```
To log events, exceptions:
```
logger.LogEvent("REQEUST", "START", EventCategory.Information);
logger.LogException(ex);
```
Example of written request:
```
{"Id":"25475f74-2ca2-41fa-9932-d6f4b1bf87a9","Url":"/api/test","Events":[{"Name":"TEST_EVENT","Value":"1","Category":"Information"}],"Exceptions":[{"Message":"TEST_EXCEPTION","StackTrace":"   at Tests.ClockCheckerFileDecoratorTest.CreateRequest() in C:\\Users\\Shevchenko\\source\\repos\\OneLog\\test\\OneLog.Tests\\ClockCheckerFileDecoratorTest.cs:line 95","InnerExceptions":[]}]}
```
Then, you can configure [Filebeat](https://www.elastic.co/beats/filebeat) to ship logs into your storage.