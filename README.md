# JwtAuthDotNet

A JWT authentication API built with **ASP.NET Core** and **Entity Framework Core**. It covers user registration, login with secure password hashing, JWT access token generation, and a refresh token flow.

> Learning project to understand how token-based authentication works in .NET.

## Features

- User registration with salted password hashing (ASP.NET Core Identity `PasswordHasher`)
- Login that verifies the password and returns a signed JWT
- JWT access tokens with claims, issuer, audience, and expiry (HMAC-SHA256)
- Refresh token endpoint to issue a new access token
- DTO / Entity separation so sensitive fields are not exposed
- Users stored with EF Core (`UserDbContext`) using `Guid` identifiers
- Secrets kept out of source control with User Secrets

## Tech Stack

- C#, ASP.NET Core Web API
- Entity Framework Core, SQL Server
- JWT Bearer authentication (`Microsoft.AspNetCore.Authentication.JwtBearer`)
- ASP.NET Core Identity `PasswordHasher`
- Scalar / Postman for testing

## How It Works

```
Client                                   API
  │  POST /api/auth/register               │  hash password, save user
  │ ─────────────────────────────────────► │
  │  POST /api/auth/login                  │  verify password
  │ ─────────────────────────────────────► │  create JWT (+ refresh token)
  │ ◄───────────────────────────────────── │
  │  Authorization: Bearer <access token>  │  validate signature + expiry
  │ ─────────────────────────────────────► │  [Authorize] endpoints
  │  POST /api/auth/refresh-token          │  issue a new access token
  │ ─────────────────────────────────────► │
```

## Project Structure

```
JwtAuthDotNet/
├── Controllers/
│   └── AuthController.cs     # register, login, refresh-token
├── Data/
│   └── UserDbContext.cs      # EF Core DbContext
├── Entities/
│   └── User.cs               # user stored in the database
├── Migrations/               # EF Core migrations
├── Models/                   # request and response DTOs
│   ├── RefreshTokenRequestDto.cs
│   ├── TokenResponseDto.cs
│   └── UserDto.cs
├── Services/
│   ├── AuthService.cs        # authentication logic
│   └── IAuthService.cs
├── appsettings.json
└── Program.cs                # services, authentication, middleware
```

## Getting Started

### Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) (the version targeted by the project)
- SQL Server (LocalDB, Express, or full edition)
- EF Core tools: `dotnet tool install --global dotnet-ef`

### Configuration

Run the commands below from the folder that contains `JwtAuthDotNet.slnx`.

Do **not** commit real secrets. Store the signing key with User Secrets:

```bash
dotnet user-secrets init --project JwtAuthDotNet
dotnet user-secrets set "AppSettings:Token" "<a-random-string-at-least-32-characters-long>" --project JwtAuthDotNet
```

`appsettings.json` should only contain non-secret values:

```json
{
  "AppSettings": {
    "Token": "CHANGE_ME",
    "Issuer": "JwtAuthDotNet",
    "Audience": "JwtAuthDotNetUser"
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\<your-instance-name>;Database=JwtAuthDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

> HMAC-SHA256 requires a signing key of at least 32 characters (256 bits).

### Run

```bash
dotnet ef database update --project JwtAuthDotNet
dotnet run --project JwtAuthDotNet
```

Open Scalar at `https://localhost:<port>/scalar/v1`, or use Postman, to try the endpoints.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create a new user |
| POST | `/api/auth/login` | Log in and receive tokens |
| POST | `/api/auth/refresh-token` | Get a new access token using a refresh token |

### Example

**Register / Login request**

```json
{
  "username": "demo",
  "password": "P@ssw0rd!"
}
```

**Refresh token request**

```json
{
  "userId": "<user-id-from-login>",
  "refreshToken": "<refresh-token-from-login>"
}
```

Send the access token on protected requests:

```
Authorization: Bearer <access token>
```

## Security Notes

- Passwords are never stored in plain text; `PasswordHasher` uses a salted hash.
- A JWT payload is readable by anyone, so it must not contain secrets.
- Access tokens should be short-lived; use refresh tokens to renew them.
- Keep the signing key out of source control (User Secrets or environment variables).
- Return generic errors such as "Invalid username or password" to avoid revealing which usernames exist.

## What I Learned

- JWT structure (header, payload, signature) and how signing and validation work
- The difference between authentication and authorization
- Why DTOs and entities are separated
- How the ASP.NET Core middleware order affects authentication (`UseAuthentication` before `UseAuthorization`)
- Why `Guid` identifiers suit user records

## Roadmap

- [x] Register and login
- [x] JWT generation
- [x] Refresh token flow
- [ ] Protect more endpoints with `[Authorize]`
- [ ] Role-based authorization
- [ ] Revoke refresh tokens on logout
- [ ] Integrate with the Pet Store front end

## Author

**Jirawat Jaipean** - [GitHub](https://github.com/Newbie382)
