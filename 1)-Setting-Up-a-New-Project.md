# Setting Up a New Project
Setting up a new .NET Core Web Application.

# Clean the Project
1. Remove example content. (e.g. About/Contact views, including their action methods and navigation links.)
2. Remove Bower libraries: the configuration file and lib folder, plus references to these files (e.g. _Layout & Validation scripts partial).
3. Remove bundleconfig and unneeded files from wwwroot.
4. Review each file, deleting any unnecessary references or other code you don't want.
5. Add app.UseStatusCodePages() after routes in Startup.cs, so 404's (and other errors) are handled.
6. In Startup.cs, revise default route if needed (e.g. Remove {id?} portion of route).