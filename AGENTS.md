# AGENTS.md

Notes for anyone, human or AI agent, changing this code.

## What this is

A small desktop tool for running SQL against Oracle databases and viewing the results in a grid. It is a C#
Avalonia 11.3 app on .NET 9, cross-platform, shipped as one self-contained file per platform. The results
grid and the Oracle access come from the author's `LAWgrid` NuGet package (which brings in `Oracle.ManagedDataAccess`); the query box's highlighting comes from
`SyntaxColorizer`.

## Commands

```bash
dotnet build OracleQueryRunner.sln                # needs the .NET 9 SDK or later (no global.json)
dotnet run                                        # from the repository root
dotnet test OracleQueryRunner.sln                 # DesktopEntry tests (tests/OracleQueryRunner.Tests, net10.0)
dotnet run -- --version                           # prints "OracleQueryRunner <version>" and exits
dotnet run -- install-desktop                     # Linux: app launcher entry with the icon (uninstall-desktop)
```

The version is `<Version>` in `OracleQueryRunner.csproj`, and only there.

## Layout

The whole app is a single project at the repository root; `tests/` is excluded from it (`DefaultItemExcludes`)
and has its own test project, which compiles `DesktopEntry.cs` in directly.

- `MainWindow.axaml`: the layout. A tables list, four connection preset buttons with check marks, the SQL editor
  (`SyntaxColorizer`), Execute and Clear buttons, the `LAWgrid` results grid and a status line.
- `MainWindow.axaml.cs`: all the logic.
  - `ConnButton_Click` picks one of the four presets as the active connection.
  - `ExecuteButton_Click` runs the query through `ResultsGrid.PopulateFromOracleQueryAsync`.
  - `FetchTablesButton_Click` lists `user_tables` with `OracleConnection` on a background task; choosing a
    table fills in a `SELECT ... FETCH FIRST 100 ROWS ONLY`.
  - `LoadSettings` and `CreateDefaultSettings` read and write the presets. `AppSettings`, `ConnectionPreset` and
    the source-generated `AppJsonContext` are at the bottom of the file.
- `Program.cs`: `--version`/`-v` and `install-desktop`/`uninstall-desktop` (handled before Avalonia starts;
  `AttachConsole` on Windows so a WinExe can print), then the window.
- `DesktopEntry.cs`: the Linux `.desktop` file and icon under `$XDG_DATA_HOME` (else `~/.local/share`).
- `App.axaml`, `app.manifest`: Avalonia start-up boilerplate.
- `Assets/`: the icon. `packaging/macos/Info.plist`: the macOS bundle. `.github/workflows/build.yml`: CI.

## Rules that keep it working

- **Settings live beside the executable.** `oracle_query_settings.json` is read from the folder of
  `Environment.ProcessPath` (on macOS, the folder holding `OracleQueryRunner.app`: writing inside the signed
  bundle would break its seal); a default with four empty presets is written on first run. It holds connection
  strings, passwords included, in plain text. Don't commit one; `.gitignore` lists it. Never read it from
  `AppContext.BaseDirectory`: in the single-file build that is the temporary unpack folder.
- **The icon.** `Assets/AppIcon.svg` (and `AppIcon-small.svg` for 24 px and under) is the source; run
  `Assets/make-icons.sh` after changing either and commit the `.ico`, `.png` and `.icns` it writes. The `.ico`
  is the `.exe`'s `ApplicationIcon` and every window's `Icon="/Assets/AppIcon.ico"` (a new window needs it too);
  the `.png` is embedded for `install-desktop`; the `.icns` goes in the macOS bundle. `DesktopEntry.WindowClass`
  must stay the assembly name, or Linux docks won't match the window to its launcher entry.
- **One self-extracting file per download.** CI publishes with `PublishSingleFile`, self-contained,
  `IncludeNativeLibrariesForSelfExtract` and `IncludeAllContentForSelfExtract`, and checks that the publish
  folder holds exactly one file. The macOS bundle is built and sealed (`codesign --force --sign -`) on a
  `macos-15` runner, where the arm64 one must print its version.
- **Four presets, fixed.** The arrays of buttons, check boxes and labels are built in
  `InitializeConnectionControls`, and button names map to indexes in `ConnButton_Click`. Adding a preset means
  changing the XAML, that array and that switch together.
- **Keep JSON source-generated.** New settings types need a `[JsonSerializable]` entry on `AppJsonContext`.
- **Database work stays off the UI thread** (async grid call, `Task.Run` for the table list).
- Update the README with any change to how connections work; its Usage section describes the presets.

## Making a change

- Build with `-warnaserror` (CI does), run the tests, then try it against a real Oracle database; nothing tests
  the database code.
- Update `README.md` to match.

CI (`.github/workflows/build.yml`) builds and tests every push, publishes win-x64, win-arm64, linux-x64,
linux-arm64, osx-x64 and osx-arm64, refreshes the rolling `latest` pre-release from main, and makes a release
on `v*` tags (notes start with `packaging/release-install.md`).
