# VS Code User Settings

This repository contains a JSONC user-settings file for Visual Studio Code.
It collects editor, terminal, language, Git, testing, and tool preferences;
it is not a workspace configuration or a complete development environment.

## Arch Linux and CMake Tools

Install the CMake build tools and a GNU C++ toolchain:

```sh
sudo pacman -S --needed base-devel cmake ninja gdb
```

`base-devel` provides the standard build utilities, including GCC and Make.
Ninja is an optional CMake generator, and GDB is useful for debugging.

Install the **CMake Tools** extension (`ms-vscode.cmake-tools`) from the VS
Code Extensions view. The **C/C++** extension (`ms-vscode.cpptools`) is
optional, but provides C++ language features and integrates with debugging.
These extensions do not install CMake or a compiler; install those separately
with pacman.

To configure and build a CMake project:

1. Open the project folder containing its `CMakeLists.txt`.
2. Run **CMake: Select a Kit** from the Command Palette and choose the
   installed compiler.
3. Run **CMake: Configure**, selecting a project preset or generator when
   prompted.
4. Run **CMake: Build** to build the selected target.

This repository does not include CMake presets, workspace-level CMake
configuration, or extension recommendations. The checked-in `settings.json`
also has no `cmake.*` settings; CMake Tools uses its own defaults unless you
configure it for a particular project.

## What is included in `settings.json`

- **Editor and terminal:** font preferences and fallbacks, ligatures, bracket
  guides, whitespace rendering, formatting behavior, smooth scrolling, cursor
  behavior, terminal font and size, and a 5,000-line terminal scrollback.
- **Workbench and chat:** Explorer and debugging presentation preferences,
  inline chat behavior, change explanations, word wrap, mouse-wheel zoom, and
  confirmation behavior for selected file operations.
- **Language and editing:** TypeScript and JavaScript formatting, Rust Analyzer
  formatting, TypeScript SDK/import preferences, Python basic type checking,
  JSON schemas, file associations, and editor behavior for plaintext and GitHub
  Issues.
- **Files and search:** whitespace and newline handling, generated/build output
  exclusions, and read-only patterns for dependency and generated files. Some
  paths are specific to the VS Code monorepo.
- **Git and GitHub:** branch protection prompts, Git diagnostics, worktree
  settings, and GitHub Pull Requests extension preferences.
- **Testing and debugging:** test auto-runs, JavaScript and extension-test
  output paths, and LCOV coverage paths and watch commands. Several paths and
  scripts assume the relevant VS Code repository files exist.
- **Other tools and integrations:** ESLint, Emmet, Gulp, Rust Analyzer, npm,
  Code Runner, Live Server, and Azure MCP settings. Azure MCP is read-only and
  enables Kusto; GitHub Copilot is disabled for all languages by default.
- **C++ Code Runner:** running an active C++ file saves it and invokes `g++`
  with `-std=c++17 -Wall`, then runs the resulting executable. This is separate
  from CMake Tools and does not build a CMake project.
- **Chat terminal approvals:** approval is configured for four named test
  scripts (`scripts/test.bat`, `scripts/test.sh`,
  `scripts/test-integration.bat`, and `scripts/test-integration.sh`). Keep
  these entries only if you trust the scripts in the workspace.

## Apply the settings

1. In VS Code, open the Command Palette with **Ctrl+Shift+P** (or
   **Cmd+Shift+P** on macOS).
2. Select **Preferences: Open User Settings (JSON)**.
3. Review `settings.json` in this repository and copy or merge the settings
   you want. Keep your existing preferences unless you intend to replace them.
4. Save the file. VS Code applies most settings immediately.

The file uses JSON with comments (JSONC), which VS Code supports in its
settings editor. Settings can vary by VS Code version and installed
extensions; remove or adjust any setting VS Code marks as unknown. Font
preferences are fallbacks, so install the fonts you want to use or change the
font list to match your system.

## Personalize

These are user-level preferences, not requirements for every workspace.
Review paths, extension settings, branch rules, test commands, and exclusions
before applying them to another project or machine.
