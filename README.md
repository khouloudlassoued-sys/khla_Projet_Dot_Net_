# DashboardData

A Blazor Server application built with .NET 10 for monitoring and managing sensor data. The project uses SQLite as its database via Entity Framework Core.

## Tech Stack

- .NET 10 / Blazor Server
- Entity Framework Core 10 with SQLite
- Bootstrap 5 + Bootstrap Icons

## Features

- View all sensors in a table or card grid (toggle view)
- Add, edit, and delete sensors
- Sensor value history tracking
- KPI cards: total count, average value, max value
- Filter sensors by critical threshold
- System log simulator
- Location and tag management

## Project Structure

```
DashboardData/
├── Components/
│   ├── Pages/          # Blazor pages (Dashboard, Add/Edit Sensor, Logs...)
│   └── UI/             # Reusable components (SensorCard, SensorTable, KpiCard)
├── Data/               # AppDbContext
├── Models/             # SensorData, Location, Tag, SensorValueHistory
├── Services/           # ISensorService, SensorService
└── Migrations/         # EF Core migrations
```

## Getting Started

**Prerequisites:** .NET 10 SDK

```bash
# Restore dependencies
dotnet restore

# Apply migrations
dotnet ef database update

# Run the application
dotnet run
```

The app will be available at `https://localhost:5001` by default.

## Database

The app uses SQLite (`app.db`). On first run, seed data is automatically inserted (2 sensors, 2 locations, 2 tags) if the database is empty.
