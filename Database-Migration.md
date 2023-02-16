# Database

## PostgreSQL
* Install latest version of PostgreSQL and set default port 5432
* Set the default configuration in Rider -> appsetings.json for the database connection

## Migrations
* Use .NET Entity Framework to handle migrations
* For adding a migration use cmd -> dotnet ef migrations add <NameOfTheMigration>
* Update then the database using cmd -> dotnet ef database update
* For removing a migration use cmd -> dotnet ef migrations remove (will remove the latest migration)
