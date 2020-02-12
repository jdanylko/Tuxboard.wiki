1. **Clone the repository** - You should have an Tuxboard.Core and a Tuxboard.UI inside a Tuxboard solution (tuxboard.sln)

2. **Change your ConnectionString** - Point to your new database (in Tuxboard.UI/appsettings.json). It's currently set to locahost and a Tuxboard database.

3. **Create the database**
   1. In the Package Manager Console in Visual Studio, select the Tuxboard.Core as the project.
   2. Type: `Add-Migration Initial` (if you get an error, add Microsoft.EntityFrameworkCore.Design and Microsoft.EntityFrameworkCore.Tools to the project using NuGet). You should see a Migrations folder after creating your migration.
   3. To update the database, type: `Update-Database` (this will create the database for you based on the connection string in the appsettings.json). This will create default data for your dashboard.

4. Run Tuxboard.UI

## Quick Links
* Check the Table of Contents on the right for more information about Tuxboard --------->
* [FAQ](FAQ)
* [To-Do's](TODOs)
