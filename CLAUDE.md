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

## Git

Work happens on `develop`; `master` is the main/PR target branch.
