# Configure Session
Configure the session to enable session data storage. This allows you to use TempData[] in your controllers, among other things.


## Add Session to the Startup Class
Note: The suggested placement of this code may not be required for session to work.
1. Install the session NuGet package (from the Package Manager Console):
```
Install-Package Microsoft.AspNetCore.Session
```
2. In the _ConfigureServices()_ method, add the following after the `services.AddMvc()` line:
```
services.AddDistributedMemoryCache();
services.AddSession(options =>
    {
        options.IdleTimeout = TimeSpan.FromHours(8);
        options.CookieHttpOnly = true;
    });
```
   - Adjust the `TimeSpan.FromHours()` call to a different time amount if needed.
3. In the _Configure()_ method, add the session middleware after the `app.UseStaticFiles()` line:
```
app.UseSession();
```