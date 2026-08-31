# AuthApi

A minimal ASP.NET Core Web API (.NET 8) with Swagger and a single hard-coded login endpoint.

## Endpoint

`POST /api/authentication/login`

Request body:
```json
{
  "username": "any",
  "password": "any"
}
```

Response (always, regardless of input) — `401 Unauthorized`:
```json
{
  "success": false,
  "message": "Invalid credentials"
}
```

## Run locally

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
cd AuthApi
dotnet restore
dotnet run
```

Then open the Swagger UI at:
- http://localhost:5142/swagger (or the port shown in the console)

## Project structure

```
AuthApi/
├── AuthApi.csproj
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
├── Controllers/
│   └── AuthenticationController.cs
└── Properties/
    └── launchSettings.json
```
