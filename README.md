# Oracle Query Runner

A desktop application for executing Oracle SQL queries and viewing results in a data grid.

## Features

- Four saved connection presets, picked with one click
- List the tables of the current schema and start a query from one
- Execute SQL queries with syntax highlighting
- View results in a sortable data grid (LAWgrid)

## Install

Download the file for your system from the
[latest release](https://github.com/Harlock123/OracleQueryRunner/releases/latest) (or the rolling
[Latest build (main)](https://github.com/Harlock123/OracleQueryRunner/releases/tag/latest)). Each is one
self-contained program; there is no .NET to install.

- **Windows** (`win-x64`, `win-arm64`): unzip and run `OracleQueryRunner.exe`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `OracleQueryRunner.app`. It isn't
  signed with an Apple developer ID, so the first time macOS won't open it: choose **Done**, then open
  **System Settings › Privacy & Security**, scroll down to the note about OracleQueryRunner and click
  **Open Anyway**. If macOS says instead that the app "is damaged and can't be opened", clear the download mark
  once in Terminal, in the folder the app is in, then open it:
  ```bash
  xattr -dr com.apple.quarantine OracleQueryRunner.app
  ```
- **Linux** (`linux-x64`, `linux-arm64`): untar and run `./OracleQueryRunner`. To put it in the app launcher
  with its icon, run `./OracleQueryRunner install-desktop` once (`uninstall-desktop` takes it out again; run
  `install-desktop` again if you move the program).

`OracleQueryRunner --version` prints the version.

## Requirements (to build it yourself)

- .NET 9.0 SDK (or later)
- Oracle database access

## Getting Started

### Build

```bash
dotnet build
```

### Test

```bash
dotnet test OracleQueryRunner.sln
```

### Run

```bash
dotnet run --project OracleQueryRunner.csproj
```

## Usage

1. On first run the app writes `oracle_query_settings.json` next to the executable (on macOS, next to
   `OracleQueryRunner.app`), with four empty
   presets. Edit it to give each preset a label and an Oracle connection string, then restart the app:
   ```json
   { "Connections": [ { "Label": "Dev", "ConnectionString": "Data Source=myserver:1521/ORCL;User Id=username;Password=password;" }, ... ] }
   ```
   The file holds passwords in plain text; don't commit it (`.gitignore` lists it).

2. Click a connection button to make it the active connection (its check box is ticked)

3. Optionally click **Fetch Tables** and pick a table to fill in a `SELECT ... FETCH FIRST 100 ROWS ONLY`

4. Write your SQL query in the query text box

5. Click **Execute Query** to run the query and display results

## Project Structure

```
OracleQueryRunner/
├── App.axaml              # Application definition
├── MainWindow.axaml       # Main window UI layout
├── MainWindow.axaml.cs    # Main window logic and the connection presets
├── Program.cs             # Entry point: --version, install-desktop, then the window
├── DesktopEntry.cs        # The Linux desktop entry install-desktop writes
├── Assets/                # The app icon (AppIcon.svg and the files make-icons.sh renders from it)
├── packaging/             # macOS Info.plist and the release notes' install section
├── tests/                 # Unit tests (xUnit)
└── .github/workflows/     # CI: build, test, single-file downloads and releases
```

## Dependencies

- [Avalonia UI](https://avaloniaui.net/) 11.3.10 - Cross-platform .NET UI framework
- [LAWgrid](https://www.nuget.org/packages/LAWgrid) 1.0.2 (NuGet) - Custom data grid with Oracle, PostgreSQL, MySQL, MongoDB, and DB2 support
- [SyntaxColorizer](https://www.nuget.org/packages/SyntaxColorizer) 1.0.1 (NuGet) - Syntax-highlighting editor for the query box

## License

See LICENSE file for details.
