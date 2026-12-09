# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

iUniversity is an early-stage .NET solution (initial commit only). The API is still the ASP.NET Core minimal-API template (`src/iUniversity.Api/Program.cs` maps a single `GET /`). Update this file as real architecture lands.

## Stack

- .NET `net11.0`, `Nullable` and `ImplicitUsings` enabled in all projects.
- Solution uses the XML solution format: `iUniversity.slnx` (not `.sln`). New projects must be added to it (`dotnet sln iUniversity.slnx add <path>`), under the `/src/` or `/tests/` solution folder to match the directory layout.
- Tests: xUnit 2.x with `coverlet.collector`; `Xunit` is a global using in the test project.

## Layout

- `src/iUniversity.Api` — ASP.NET Core web API (`Microsoft.NET.Sdk.Web`).
- `tests/iUniversity.Common.Tests` — xUnit project. Its name implies a future `iUniversity.Common` library under `src/`; it currently has no project references and no tests.

## Commands

```bash
dotnet build iUniversity.slnx
dotnet test iUniversity.slnx
dotnet test iUniversity.slnx --filter "FullyQualifiedName~Namespace.ClassName.MethodName"   # single test
dotnet test iUniversity.slnx --collect:"XPlat Code Coverage"                                # coverage via coverlet
dotnet run --project src/iUniversity.Api                       # http://localhost:5056
dotnet run --project src/iUniversity.Api --launch-profile https # https://localhost:7064
```

## Docker

`docker-compose.yml` (project name `iuniversity`) runs the API plus SQL Server, Redis and Keycloak on Linux containers, all on the `iuniversity-backend` bridge network. Secrets and host ports come from `.env` (git-ignored; copy `.env.example`).

```bash
docker compose up -d --build        # API http://localhost:5056, Keycloak http://localhost:8180
docker compose down                 # add -v to wipe the mssql/redis/keycloak volumes
```

- API image: `src/iUniversity.Api/Dockerfile`, built with the **repo root** as context (so future `src/` project references resolve). Listens on 8080 inside the container.
- Config reaches the API as env vars: `ConnectionStrings__Database`, `ConnectionStrings__Redis`, `Keycloak__Authority`, `Keycloak__MetadataAddress`. Inside the network use service names (`mssql`, `redis`, `keycloak:8080`), not localhost.
- Keycloak runs `start-dev` (embedded H2 in a volume). `KC_HOSTNAME` is the host URL so token issuer = `http://localhost:8180/realms/<realm>`, while `KC_HOSTNAME_BACKCHANNEL_DYNAMIC` lets the API fetch metadata via `keycloak:8080`. Realm JSON exports in `docker/keycloak/import/` are imported on startup.
- The API waits for healthy `mssql`, `redis` and `keycloak` before starting.

## CI

GitHub Actions, `.github/workflows/ci.yml` (push/PR to `master` and `develop`): a single job with a **Build** step (restore + `dotnet build -c Release -warnaserror`, so warnings fail CI) and a **Unit tests** step (`dotnet test --no-build` with TRX + coverlet coverage, uploaded as the `test-results` artifact). Test projects are picked up only if they're in `iUniversity.slnx`.

## Git

Work happens on `develop`; `master` is the main/PR target branch.
