# AssetLink wiki – Computer Management System
Welcome to the official documentation for Inventory Tracker, a modern asset management system designed for tracking computer hardware, user assignments, and operational status.

## Overview
Inventory Tracker is a full-stack web application that helps organizations manage computer inventories. It includes a .NET 9 backend and a frontend built with vanilla JavaScript and Bootstrap. The system supports full CRUD operations, user-to-device assignments, and status monitoring.

## Features
*     💻 Computer Management: CRUD operations for computer assets.
*     👥 User Assignments: Assign/unassign computers to users.
*     🛠️ Detailed Asset Info: Track specs, serials, warranty, and purchase data.
*     📊 Status & Filtering: Real-time status + client-side filters and pagination.
*     📱 Responsive UI: Bootstrap-powered layout for all devices.

## Architecture
### Backend (.NET 9 + SQLite)
*     Framework: ASP.NET Core 9
*     ORM: Entity Framework Core
*     Layers: Controllers, Services, Repositories, DTOs, AutoMapper Profiles
*     Database: SQLite with InventoryDbContext

### Frontend (Vanilla JS + Bootstrap)
* Core: ES Modules, Bootstrap 5.3
* Structure: Modular JS (app.js, api.js, components, utils)
* Deployment: Static site (open index.html or use http-server)

## Setup & Installation
### Prerequisites
* [.NET 9 SDK](https://dotnet.microsoft.com/)
* [Node.js](https://nodejs.org/) (optional for local frontend server)
* Git + code editor (e.g., VS Code)

## 1. Backend
 `git clone https://github.com/jnrpurin/AssetLink.git`
 `cd AssetLink/solution/backend/InventoryTracker`
 `dotnet restore`
 `dotnet ef database update`
 `dotnet run`

## 2. Frontend
 `cd ../../frontend/Inventory-frontend`
 `npx http-server .`

## Testing
### Unit Tests
* Location: InventoryTracker.Service.Tests
* Frameworks: xUnit + Moq
 `dotnet test backend/InventoryTracker.Service.Tests/InventoryTracker.Service.Tests.csproj`

## API Endpoints

| Resource  | Method | Endpoint                   | Description                                                                      |
|-----------|--------|----------------------------|----------------------------------------------------------------------------------|
| Computers | GET    | `/api/Computers`          | Retrieve a list of all computers.                                               |
| Computers | GET    | `/api/Computers/{id}`     | Retrieve a specific computer by ID.                                             |
| Computers | POST   | `/api/Computers`          | Create a new computer.                                                          |
| Computers | PUT    | `/api/Computers/{id}`     | Update an existing computer.                                                    |
| Computers | DELETE | `/api/Computers/{id}`     | Delete a computer by ID.                                                        |
| Computers | POST   | `/api/Computers/assign`   | Assign a computer to a user. Ends any previous active assignment for that computer. |
| Users     | GET    | `/api/Users`              | Retrieve a list of all users.                                                   |
| Users     | GET    | `/api/Users/{id}`         | Retrieve a specific user by ID.                                                 |
| Users     | POST   | `/api/Users`              | Create a new user.                                                              |
| Users     | PUT    | `/api/Users/{id}`         | Update an existing user.                                                        |
| Users     | DELETE | `/api/Users/{id}`         | Delete a user by ID.                                                            |

## Future Enhancements
* ✅ Server-side filtering & pagination
* 🔐 JWT Authentication + Role-based Access
* 🧑‍🎨 Improved UI components (dropdowns, toasts, modals)
* 📝 Audit logs (who, what, when)
* 🐳 Docker containerization
* 🔄 CI/CD pipeline
* ⚛️ Frontend migration to React or Vue


