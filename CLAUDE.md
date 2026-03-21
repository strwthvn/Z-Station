# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Goob Station (Z-Station) — a fork of Space Station 14, a multiplayer space station simulation game. Built on the RobustToolbox engine (git submodule). C# on .NET 9.0, using an ECS (Entity Component System) architecture with YAML prototype definitions.

## Build & Run Commands

```bash
# First-time setup
python3 RUN_THIS.py              # Init submodules and download engine
dotnet restore                   # Restore NuGet packages

# Build
dotnet build                                    # Debug build
dotnet build --configuration DebugOpt --no-restore /m  # CI build (optimized debug)

# Run (convenience scripts)
./runserver.sh        # Start server (or runserver.bat on Windows)
./runclient.sh        # Start client (or runclient.bat on Windows)

# Tests
dotnet test --no-build --configuration DebugOpt Content.Tests/Content.Tests.csproj
dotnet test --no-build --configuration DebugOpt Content.IntegrationTests/Content.IntegrationTests.csproj

# YAML Linter (validates prototype YAML files)
dotnet build Content.YAMLLinter/Content.YAMLLinter.csproj
```

Build configurations: `Debug`, `DebugOpt` (CI default), `Release`, `Tools`.

## Architecture

### Project Layout

The codebase follows a client/server split with shared code:

- **Content.Server** — Server-side gameplay logic (authoritative game state)
- **Content.Client** — Client-side rendering, UI, input handling
- **Content.Shared** — Code shared between client and server (components, systems, constants)
- **Content.Goobstation.\*** — Fork-specific features split the same way:
  - `.Client`, `.Server`, `.Shared` — Goob-specific gameplay code
  - `.Common` — Common utilities
  - `.Maths` — Math utilities
  - `.UIKit` — UI framework extensions
- **Content.Server.Database** / **Content.Shared.Database** — EF Core database models (PostgreSQL + SQLite)
- **RobustToolbox/** — Engine submodule (graphics, networking, ECS framework, UI)
- **Pow3r/** — Power system simulation

### Resources Directory

- `Resources/Prototypes/` — YAML entity/item/system definitions (850+ subdirectories)
- `Resources/Textures/` — Sprite assets (.rsi format with meta.json)
- `Resources/Audio/` — Sound assets
- `Resources/Maps/` — Map files
- `Resources/Locale/` — Localization files (en-US, ru-RU, etc.)
- `Resources/ServerInfo/` — Server config and guidebook content

### ECS Pattern

Gameplay is built on Entity Component System. Components are data-only C# classes; Systems contain logic. Entities are defined via YAML prototypes in `Resources/Prototypes/` and composed of components. Code is organized by functional domain (e.g., `Content.Server/Weapons/`, `Content.Shared/Body/`).

## Code Style

Enforced via `.editorconfig`:
- 4-space indentation, UTF-8, max 120 char lines, file-scoped namespaces
- `var` preferred everywhere
- Allman brace style (braces on new lines)
- Private fields: `_camelCase`; public members/properties/methods: `PascalCase`; locals/params: `camelCase`
- Interfaces prefixed with `I`, type parameters prefixed with `T`
- Space after cast: `(int) x`

## CI Checks (Required to Merge)

All of these must pass (bors merge gate, 30-minute timeout, squash merge):
- Build & Test Debug / Release
- Test Packaging
- YAML Linter
- YAML RGA schema validator
- YAML map schema validator
- Validate RSIs

## PR Changelog Format

PRs require a changelog block in the description:
```
:cl:
- add: Added fun!
- remove: Removed fun!
- tweak: Changed fun!
- fix: Fixed fun!
```

## Key Dependencies

- .NET 9.0, C# 12, nullable enabled
- NUnit 3 (testing), BenchmarkDotNet (benchmarks)
- EF Core 9.0 with Npgsql (PostgreSQL) and SQLite
- Centralized package versions in `Directory.Packages.props`

## Solution File

`SpaceStation14.sln` — the main solution containing all content projects, tests, and tools.
