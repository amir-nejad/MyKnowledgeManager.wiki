This project is the place of all database-related classes and is the database hub.

## Folders
* **Data:** Context Class (ApplicationDbContext), Repository class (A hub between ApplicationDbContext and services), and all related configurations are here.
* **Migrations:** Database applied migrations.


## Files
* **DefaultInfrastructureModule.cs:** This class is an Autofac Module implementation and is used for registering common services and other modules.
* **EmailSender.cs:** This class is an Implementation for the EmailSender service.
* **StartupSetup.cs:** This class is static and contains one extension method for DbContext.