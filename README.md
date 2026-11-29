# Hotel Booking API

A REST API for hotel room booking: hotels, rooms, users and reservations.

**Stack:** ASP.NET Core Web API · C# · Entity Framework Core · SQL Server

## What's inside

- `Controllers/HotelController` — hotels and rooms
- `Dtos` — `HotelDto`, `RoomDto`, `BookRoomDto`
- `Models` — `Hotel`, `Room`, `User`
- EF Core migrations under `Migrations/`

## Running it

```bash
dotnet ef database update
dotnet run
```

Swagger is enabled in development.
