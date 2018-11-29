## Session Variables
A quick guide to setting up Session Variables. This guide is based on using the ASP.NET Core Web App (MVC) template in Visual Studio 2017. 

### Dependencies:
You can install the following packages my right-clicking either `Dependencies` or `NuGet` in your project directory, and selecting `Add Packages...`:
```
Microsoft.AspNetCore.Session
Microsoft.AspNetCore.Mvc
```

### Update Startup.cs
In the `public void ConfigureServices()` section, add the following lines of code (usually below the `services.AddMvc().SetCompatibilityVersion()` line:
```
services.AddDistributedMemoryCache();
services.AddSession();
```

In the `public void Configure()` section, ensure you have the following lines of code (you should already have the top three lines. Ensure you add `app.UseSession();`:
```
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseSession();
```

### Adding Session Variables to Controller
You need to add the following namespaces to the top of your file:
```
Using Microsoft.AspNetCore.Session;
Using Microsoft.AspNetCore.Http;
```

To set a session variable, use the following code:
```
HttpContext.Session.SetString("name of session variable", "value of the session variable");
HttpContext.Session.SetInt32("name of session variable", 10);
```

To return a session variable, use the following code:
```
var result = HttpContext.Session.GetString("name of session variable");
var result = HttpContext.Session.GetInt32("name of session variable");
```