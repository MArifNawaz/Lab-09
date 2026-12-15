# Lab 09 - Product Management System (ASP.NET Core MVC)

This lab is an ASP.NET Core MVC CRUD application for managing products using **ADO.NET (`Microsoft.Data.SqlClient`)** and SQL Server.

## Features
- List products
- Create a new product
- Edit product details
- Delete a product

## Tech Stack
- ASP.NET Core MVC (.NET 8)
- ADO.NET (`Microsoft.Data.SqlClient`)
- SQL Server / LocalDB

## Project Structure
```text
Lab09/
└── Lab9/
    ├── Controllers/
    │   ├── HomeController.cs
    │   └── ProductsController.cs
    ├── Data/
    │   └── ProductRepository.cs
    ├── Models/
    │   ├── Product.cs
    │   └── ErrorViewModel.cs
    ├── Views/
    │   ├── Products/ (Index/Create/Edit/Delete)
    │   └── Shared/
    ├── appsettings.json
    ├── Program.cs
    └── pms_mvc_example.csproj
```

## Configuration
Update the connection string in `Lab9/appsettings.json` if needed:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=pmsdb;Integrated Security=True;Pooling=False;Encrypt=True;Trust Server Certificate=True"
}
```

## Run Locally
```bash
cd Lab9
dotnet restore
dotnet run
```

Then open the URL shown in the console and navigate to `/Products`.

## Source
Based on: https://github.com/Haseeb123345/lab-9
