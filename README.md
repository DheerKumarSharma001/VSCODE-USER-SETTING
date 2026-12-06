# VS Code User Settings

A guide to the Visual Studio Code settings described for this repository. They
are organized into sections in a JSONC settings configuration.

## Apply the settings

1. In VS Code, open the Command Palette with **Ctrl+Shift+P** (or
   **Cmd+Shift+P** on macOS).
2. Select **Preferences: Open User Settings (JSON)**.
3. Review the settings, then copy and merge the ones you want into the file.
   Keep any settings you already use; avoid replacing your entire configuration
   unless that is intentional.
4. Save the file. VS Code applies most settings immediately.

The configuration uses JSON with comments (JSONC), which VS Code supports in its
settings editor. Settings can vary by VS Code version and installed extensions;
remove or adjust any setting VS Code marks as unknown. In particular, the
configuration includes settings for extensions such as Rust Analyzer, Live
Server, Code Runner, LCOV, and Azure MCP.

## What the settings configure

- **Editor experience:** Cascadia Code/Fira Code font preferences, ligatures,
  bracket guides and colors, whitespace rendering, smooth cursor and scrolling,
  formatting, suggestions, linked editing, minimap appearance, and editor font
  and word-wrap preferences.
- **Chat and inline assistance:** Inline chat placement, change explanations,
  and terminal auto-approval for the four named test scripts. Auto-approval
  affects whether VS Code asks before running those commands; only keep entries
  for scripts you trust.
- **Language behavior:** Formatting and formatter choices for TypeScript,
  JavaScript, and Rust, plus plaintext and GitHub Issues editor settings.
- **Files and search:** Whitespace and newline handling, file associations,
  schema mappings, and exclusions for generated, dependency, and build output.
  `files.readonlyInclude` also marks selected dependency and generated files as
  read-only in the editor.
- **TypeScript and tools:** TypeScript SDK and import preferences, ESLint,
  Emmet, Gulp, Rust Analyzer, npm, and Code Runner configuration. The C++ Code
  Runner command compiles the active file with `g++` before running it.
- **Git and GitHub:** Branch protection prompts, Git diagnostics, worktree
  inclusion, and GitHub Pull Requests extension preferences.
- **Testing and debugging:** Test auto-runs, JavaScript and extension-test
  output locations, and LCOV coverage paths and watch commands.
- **Workbench and AI:** Explorer behavior, debugging presentation, skill
  locations, and AI integrations. GitHub Copilot is disabled for all languages
  by default; Azure MCP is configured read-only and enables Kusto.

## Personalize

These are user-level preferences, not requirements for every workspace. Change
the font names, font sizes, paths, extension settings, and exclusions to suit
your machine and projects. Settings that refer to repository directories or
scripts are most useful when those paths exist in the current workspace.
