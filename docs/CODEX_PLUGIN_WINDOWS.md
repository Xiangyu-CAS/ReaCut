# Windows local MCP transport (experimental)

This is a local source-build workflow for Windows x64. It is not a claim of
official Windows plugin support. See issue #26 for the original report.

## Prerequisites

- Windows 10/11 x64, Git, Node.js 24.11+ (24.x) or 26+, npm, Python 3 and local Codex.
- A ReaCut build containing the Windows stdin fix. The unmodified v0.9.1
  Windows installer was observed to disconnect on the first real MCP call.
- For packaging, see the existing media-tool prerequisites in [MEDIA_TOOLS.md](MEDIA_TOOLS.md).

## Build and configure

From PowerShell in a checkout containing the fix:

```powershell
npm.cmd ci
npm.cmd run dist:win
```

Install the resulting Windows build, or use its unpacked executable if present.
Use the absolute path to the executable containing this fix (not the original
unpatched release). For example, from the same checkout:

```powershell
$env:REACUT_APP = (Resolve-Path '.\release\win-unpacked\ReaCut.exe').Path
$python = (Get-Command python.exe -ErrorAction Stop).Source
$launcher = (Resolve-Path '.\plugin\scripts\launch.py').Path
& $python $launcher --check
```

To persist the application path for the Python launcher, create the local
configuration file at ~/.config/reacut/plugin.json with a JSON object containing
the absolute executable path under the key "app". Use your actual path.
Alternatively, set REACUT_APP in the MCP server environment.

Register the launcher as a local stdio MCP server in Codex. For example, with
the Codex CLI available:

```powershell
codex mcp add reacut --env "REACUT_APP=$env:REACUT_APP" -- $python $launcher
codex mcp list
```

Restart or open a fresh local Codex session and request `reacut_state`.
Discovery alone is not sufficient: the first actual editor call must return
successfully. If using the marketplace plugin for the embedded sidebar, ensure
its Python command resolves on Windows (the current manifest uses python3).
The direct stdio setup above does not by itself establish embedded sidebar
support.

## Validation

The original experiment reproduced a disconnect on Windows with the release
executable when the launcher forwarded the first editor call. An isolated copy
of the runtime using fd 0 directly successfully returned editor state and
accepted synthetic PNG imports and timeline edits. The Windows-only branch
in the source fix preserves process.stdin on other platforms. No network
transport or dependencies are added.

Before declaring Windows plugin support, verify a freshly packaged Windows
build (including repeated real MCP calls, panel loading, and clean shutdown)
and run the existing macOS plugin tests. Do not treat a patched development
runtime as proof of packaged or macOS compatibility.
