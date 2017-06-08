# Configure Areas
Configure areas, which each have their own MVC structure, to your project.

## Create Area Folder Structure
1. Add an _/Areas_ folder to the project root.
2. Add a folder with the name of your area to this folder (i.e. _Login_).
3. Add _/Controllers_, and _/Views_ folders to the area folder you created.
   - Optionally add _/Models_ and/or _/ViewModels_ folders as well if you know you will need them. You can also wait and add these later as needed.
4. In the _/Views_ folder, create a _/Shared_ folder.

## Add Base Files to the Area
1. In the area's _/Views_ folder, add/create `_ViewImports.cshtml` and `_ViewStart.cshtml` files.
2. In the area's _/Views/Shared_ folder, add partial views to override parts of the global _Layout file (i.e. `_Navigation.cshtml`), or create a `_Layout.cshtml` file unique to this area.

## Adding Controllers/Views
1. Create a new controller class in the area's _/Controllers_ folder.
2. Add the `[Area("AreaName")]` attribute to the controller class.
3. Create a folder with the same name as the area in the area's _/Views_ folder.
4. Add an action method to return a view to the controller, and add a view to the _/View/ControllerName_ folder.

## Add Area Routing
To route to areas, add the following route mapping to the _Startup.cs_ file:
```
routes.MapRoute(
    name: "areaRoute",
    template: "{area:exists}/{controller=Home}/{action=Index}");
```