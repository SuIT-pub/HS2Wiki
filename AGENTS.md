# AGENTS.md

## Cursor Cloud specific instructions

This is a **BepInEx plugin** (C# / .NET Framework 4.6) for the Unity game **Honey Select 2**. It is a single-project solution that compiles to `HS2Wiki.dll`.

### Build

```bash
dotnet build            # Debug build
dotnet build -c Release # Release build
```

Output goes to `bin/Debug/` or `bin/Release/`. NuGet packages are restored automatically from `nuget.org`, `nuget.bepinex.dev`, and `nuget.samboy.dev`.

### Key caveats

- **No test suite exists.** There are no unit or integration test projects. Build verification (`dotnet build`) is the primary automated check.
- **No linter is configured.** There is no `.editorconfig`, Roslyn analyzer ruleset, or standalone lint tool beyond the `BepInEx.Analyzers` NuGet package (which runs during build).
- **Runtime testing is not possible in a headless Linux VM.** The plugin targets the `StudioNEOV2` process of Honey Select 2 (a Windows-only Unity game). It cannot be executed or manually tested here.
- **Vendored packages directory** (`packages/`) contains `HS2API.dll` and other Illusion game reference assemblies referenced via `HintPath` in the `.csproj`. Do not delete this directory.
- **.NET SDK 8.0** is required for building. The project targets `net46` but the SDK-style project file resolves the targeting pack via NuGet automatically.
