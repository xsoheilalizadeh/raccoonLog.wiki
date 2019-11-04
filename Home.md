Welcome to the raccoonLog wiki!
### Configuration 
First of all we need to add raccoonLog services into the ASP.NET Core built-in container, `AddRaccoonLog` registers [HttpContextAccessor](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-context) and request/response handlers by default.

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddRaccoonLog(builder =>
    {
        builder.AddHttpLogging();
    });
}
```
After that we should register raccoonLog middelware and enable HTTP logging:
```c#
app.UseRaccoonLog(builder =>
{
    builder.EnableHttpLogging();
});
```
### Disabling Console Logging
Console logging by default is enabled if you want to disable it use `EnableConsoleLogging`:
```c#
services.AddRaccoonLog(builder =>
{
    builder.AddHttpLogging(options =>
    {
        options.EnableConsoleLogging = false;
    });
});
```
### Ignoring Content Types / Headers
In raccoonLog you're able to ignore every content type or headers in request/response.

_In response html content type ignored by default._
```c#
services.AddRaccoonLog(builder =>
{
    builder.AddHttpLogging(options =>
    {
       options.Request.IgnoreHeaders.Add("x-foo");
       // or
       options.Response.IgnoreHeaders.Add("x-foo");
       
       options.Request.IgnoreContentTypes.Add("application/xml");
       // or
       options.Response.IgnoreContentTypes.Add("application/xml");
    });
});
```



