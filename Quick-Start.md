1. **Clone the repository** - You should have a Tuxboard.Core with three projects:
> * **StaticDashboard** - A simple, static dashboard written with Razor Pages with no user-specific data; Great for a set number of widgets for every user.
> * **UserSpecificDashboard** - User-specific dashboard using ASP.NET MVC Core with Controllers.
> * **UserDashboard** - Another User-specific dashboard using ASP.NET 5 Razor Pages; Uses Microsoft Identity for user-management.

2. **Change your ConnectionString** - Point to your new database (in appsettings.json). It's currently set to localhost and a Tuxboard database. Name your connection setting "TuxboardConfig"
```
    {
        "Logging": {
            "LogLevel": {
                "Default": "Information",
                "Microsoft": "Warning",
                "Microsoft.Hosting.Lifetime": "Information"
            }
        },
        "AllowedHosts": "*",
        "TuxboardConfig": {
            "ConnectionString": "Server=localhost;Database=Tuxboard;Trusted_Connection=True;",
            "Schema": "dbo"
        }
    }
```
3. **Create the database**
   1. In the Package Manager Console in Visual Studio, select the Tuxboard.Core as the project.
   2. Type: `Add-Migration Initial` (if you get an error, add Microsoft.EntityFrameworkCore.Design and Microsoft.EntityFrameworkCore.Tools to the project using NuGet). You should see a Migrations folder after creating your migration.
   3. To update the database, type: `Update-Database` (this will create the database for you based on the connection string in the appsettings.json). This will create default data for your dashboard.

4. Run one of the projects.

## Quick Links
* Check the Table of Contents on the right for more information about Tuxboard --------->
* [FAQ](FAQ)
* [To-Do's](TODOs)
