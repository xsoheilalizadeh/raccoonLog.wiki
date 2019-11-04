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

### Sensitive Data Protection
You have two option to protect your data `Encrypt` or `Truncate`:
##### Encrypt
The data will encrypt by SHA256 algorithm.
##### Truncate
Based on your data length it truncate half of that. 

#### Request
In request you're able to protect the `Cookies`, `Forms` and `Parameters`, `Headers`:

_By default **Password** and **ConfirmPassword** has protected._
```c#
services.AddRaccoonLog(builder =>
{
    builder.AddHttpLogging(options =>
    {
        options.SensitiveData.Request.Forms.Add("Code",ProtectType.Encrypt);
            
        options.SensitiveData.Request.Cookies.Add("boo.cookie",ProtectType.Truncate);
        
        options.SensitiveData.Request.Parameters.Add("x_param",ProtectType.Encrypt);
        
        options.SensitiveData.Request.Headers.Add("x-boo-header",ProtectType.Encrypt);
    });
});
```

#### Response
In response you're able to protect `Headers`:
```c#
services.AddRaccoonLog(builder =>
{
    builder.AddHttpLogging(options =>
    {
        options.SensitiveData.Response.Headers.Add("x-boo-header",ProtectType.Encrypt);
    });
});
```
#### Claims
Since the raccoonLog logs claims I considered claims protection too:
```c#
services.AddRaccoonLog(builder =>
{
    builder.AddHttpLogging(options =>
    {
        options.SensitiveData.Claims.Add(JwtRegisteredClaimNames.Email,ProtectType.Encrypt);
    });
});
```
#### Limitation
Currently raccoonLog doesn't support HTTP request/response body data protection.

