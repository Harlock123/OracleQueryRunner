<!-- The start of every tagged release's notes (build.yml puts it before GitHub's generated changelog). -->
## Install

One download per system, with everything inside (no .NET to install). On first run the app writes
`oracle_query_settings.json` beside itself (on macOS, beside `OracleQueryRunner.app`) for your connection presets;
see the README's Usage section.

- **Windows** (`win-x64`, `win-arm64`): unzip and run `OracleQueryRunner.exe`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `OracleQueryRunner.app` (drag it to Applications if you like). It isn't signed with an Apple developer ID, so the first time macOS won't open it ("Apple could not verify OracleQueryRunner is free of malware"): choose **Done**, then open **System Settings › Privacy & Security**, scroll down to the note about OracleQueryRunner and click **Open Anyway** (and **Open Anyway** again, with your password). After that it opens like any other app. If macOS says instead that it "is damaged and can't be opened", it isn't: in Terminal, in the folder the app is in, clear the download mark once, then open it:
  ```bash
  xattr -dr com.apple.quarantine OracleQueryRunner.app
  ```
- **Linux** (`linux-x64`, `linux-arm64`): untar and run `./OracleQueryRunner`. To put it in the app launcher with its icon, run `./OracleQueryRunner install-desktop` once.
