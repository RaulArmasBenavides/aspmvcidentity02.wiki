Commands 

Enable-Migrations -ContextTypeName WebApplication1.Models.TiendaContext -MigrationsDirectory:TiendaMigrations -Force

Enable-Migrations -ContextTypeName MiIdentityMVC.Models.TiendaContext -MigrationsDirectory:TiendaMigrations -Force
 
Add-Migration -configuration WebApplication1.TiendaMigrations.Configuration Initial -IgnoreChanges -Force
 
update-database -configuration WebApplication1.TiendaMigrations.Configuration -Force
 
Enable-Migrations -ContextTypeName WebApplication1.Models.ApplicationDbContext -MigrationsDirectory:Migrations -Force
 
Add-Migration -configuration WebApplication1.Migrations.Configuration nuevaDB -Force
 
update-database -configuration WebApplication1.Migrations.Configuration -Force