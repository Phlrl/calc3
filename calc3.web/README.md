# calc3.web

Blazor Web App host for the calorie tracker UI.

## Prerequisites

- .NET SDK 10.x

Check installed SDK:

```bash
dotnet --version
```

## Build

From this folder (`calc3.web`):

```bash
dotnet restore
dotnet build -c Debug
```

Build explicitly against the project file:

```bash
dotnet build calc3.web.csproj -c Debug
```

## Run

Run with the default launch profile (uses `Properties/launchSettings.json`):

```bash
dotnet run --project calc3.web.csproj
```

Run explicitly with HTTP profile:

```bash
dotnet run --project calc3.web.csproj --launch-profile http
```

Run explicitly with HTTPS profile:

```bash
dotnet run --project calc3.web.csproj --launch-profile https
```

Run with file watching (auto-rebuild/reload while developing):

```bash
dotnet watch --project calc3.web.csproj run
```

## Debug

### VS Code

1. Open this repository in VS Code.
2. Set breakpoints in `.razor` or `.cs` files.
3. Start debugging with `F5` and choose the .NET launch target for `calc3.web`.
4. Trigger the page action (for example, click `Eintragen` on `/tracker`).

If breakpoints are skipped:

1. Stop all debug sessions.
2. Rebuild in Debug mode:

```bash
dotnet clean
dotnet build -c Debug
```

3. Re-add the breakpoint on an executable line inside the method body (not on the method signature).
4. Start `F5` again.

For component event handlers (`@onclick`, `@onchange`, ...), make sure the page/component is interactive (for example `@rendermode InteractiveServer` on the page, or render mode set at routes level).

### Terminal-first debugging

Run with detailed logs:

```bash
dotnet run --project calc3.web.csproj --verbosity normal
```

Watch and debug faster during development:

```bash
dotnet watch --project calc3.web.csproj run
```

## Useful maintenance commands

Clean build outputs:

```bash
dotnet clean calc3.web.csproj
```

List available launch profiles:

```bash
cat Properties/launchSettings.json
```