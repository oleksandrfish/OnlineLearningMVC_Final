# Online Learning MVC (Final Prepared)

This project is a finished skeleton for a **Online Learning** platform built on ASP.NET Core MVC.
It follows the teacher's structure and includes:
- Identity with roles (Admin, Teacher, Student) and DisplayName property
- Seed data (admin user + sample teachers, students, courses)
- Validation on models, PartialView for delete confirmation, TempData alerts
- SelectLists for related entities, Cookie-based cart (favorites/enrollments), service abstraction
- Email sender service (SMTP) wired for Identity (configure SMTP in appsettings)

Default admin credentials: **admin@local.dev / Admin123!**

How to run:
1. Install .NET 8 SDK (or update csproj).
2. From project root:
   - `dotnet restore`
   - `dotnet tool install --global dotnet-ef` (if needed)
   - `dotnet ef migrations add Init`
   - `dotnet ef database update`
   - `dotnet run`

After run, DB file `onlinelearning.db` will be created (SQLite). You can then register users, test roles, create courses, add to cart, and check email sending (configure SMTP in appsettings.json).
