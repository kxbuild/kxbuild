# Develop iOS apps with AI coding agents and kxapp

**English** · [简体中文](../zh/ai-agents.md)

An AI coding agent — Claude Code, GitHub Copilot, Cursor, Codex, Windsurf — writes the code; kxapp lets it verify the result the way you would: build the app, install it on your iPhone, launch it, read its logs, take a screenshot, inspect the view hierarchy, tap through the screens, debug with breakpoints and, with kxstore, upload the build and publish it on App Store Connect. All of this works on Windows, Linux and macOS.

There are two ways to connect an agent, and they combine.

## 1. MCP servers (recommended)

`kxapp mcp` and `kxdevice mcp` serve the Model Context Protocol over stdio. Register them once with your agent and it gets a tool for each action.

**Claude Code**

```
claude mcp add kxapp -- kxapp mcp
claude mcp add kxdevice -- kxdevice mcp
```

**Cursor, Windsurf, Codex and other MCP clients** — add this to the client's MCP configuration (`.cursor/mcp.json`, `.mcp.json`, …):

```json
{
  "mcpServers": {
    "kxapp": { "command": "kxapp", "args": ["mcp"] },
    "kxdevice": { "command": "kxdevice", "args": ["mcp"] }
  }
}
```

**VS Code with the KXApp extension** registers both servers with Copilot's agent mode automatically; in Cursor the extension registers them too. The extension also offers *KXApp: Copy MCP Server Configuration for AI Tools*, which puts the JSON above (with the installed paths) on the clipboard.

What the agent can then do:

| Server | Tools |
| --- | --- |
| `kxapp` | `project_info`, `build_project`, `run_app` (build → install → launch, optionally logs and a screenshot), `test_project`, `create_project`, `list_templates`, `resolve_packages`, `doctor`, `license_status` |
| `kxdevice` | `list_devices`, `list_apps`, `install_app`, `launch_app`, `kill_app`, `screenshot`, `view_hierarchy`, `logs`, `syslog`, `crash_logs`, `app_ui_find` / `app_ui_tap` / `app_ui_swipe` / `app_ui_text` / `app_ui_do` / `app_ui_wait` (operate a Debug build made by kxapp, nothing else installed on the iPhone), `ui_tap` / `ui_swipe` / `ui_type` / `ui_find` / `ui_source` (the whole device through WebDriverAgent: system permission prompts, other apps, the home screen), `screen_elements` (what is in front on the screen), `debug_launch` / `debug_breakpoint` / `debug_continue` / `debug_backtrace` / `debug_variables` / `debug_evaluate` / `debug_output` / `debug_stop`, `forward_port` |

Then ask for what you want: *"Build and run the app on my iPhone, wait ten seconds and show me a screenshot and the logs"*, *"Set a breakpoint in `ContentView.body`, run, and tell me the values when it stops"*, *"Tap the Login button and check what the screen shows"*.

Tools that only read (devices, logs, screenshots, the view hierarchy) are marked read-only, so most clients run them without asking. A tool that fails returns the reason and the one thing to do about it; a missing license, for example, asks for `kxapp license activate <code>` or `kxapp license trial`.

A personal license runs one build at a time per computer. With two agents working at once, the later build is refused with the reason; have that agent retry when the first build is done.

## 2. The command line with `--json`

Every kxapp and kxdevice command accepts `--json`: stdout becomes one JSON event per line, so an agent that runs shell commands reads results instead of parsing text.

```
kxapp build MyApp.xcodeproj --json --no-ipa
kxapp run MyApp.xcodeproj --json --wait-logs 10s --screenshot build/run.png --view-hierarchy build/views.json
kxapp test MyApp.xcodeproj --json
```

- The last `{"type":"result"}` line carries `data.success`; compiler problems arrive as `{"type":"diagnostic"}` events with file, line, column, severity and message.
- `kxapp run` builds, prepares the device, installs, launches and (with the flags above) collects the app's logs, a screenshot and the view hierarchy, then returns while the app keeps running. Its result says which step it reached and, on failure, `failure.reason` and `failure.hint`.
- The exit code names the class of failure: 2 usage, 3 license, 4 no usable device, 5 build failed, 6 tests failed, 7 install or launch failed. Scripts and agents branch on it without parsing anything.
- Logs are bounded: `kxdevice ostrace --pid <pid> --duration 10s --count 500 --json` ends on its own and reports why.

## 3. Tell the agent about the project: AGENTS.md

Projects created with `kxapp project create` contain an `AGENTS.md` that tells an agent which container to build, the commands above, how to read their results and how to set up the MCP servers. Agents read it on their own (Claude Code, Codex, Cursor and Copilot all look for it).

For an existing project, create `AGENTS.md` in the project root with at least:

```markdown
# Working on MyApp with an AI coding agent

This iOS project is built with KXApp on Windows, Linux and macOS; use kxapp instead of xcodebuild.

- Build container: `MyApp.xcworkspace`
- Build: `kxapp build MyApp.xcworkspace --json --no-ipa`
- Run on the connected iPhone with logs and a screenshot: `kxapp run MyApp.xcworkspace --json --wait-logs 10s --screenshot build/run.png`
- Tests: `kxapp test MyApp.xcworkspace --json`
- App Store .ipa: `kxapp build MyApp.xcworkspace -c Release --export app-store --json`
- Read `data.success`, the `diagnostic` events and `data.failure.hint`; exit codes: 3 license, 4 no device, 5 build failed, 7 install or launch failed.
- Project edits go through `kxapp project add-package | add-resource | add-target | settings`, never through project.pbxproj by hand.
- MCP: `claude mcp add kxapp -- kxapp mcp` and `claude mcp add kxdevice -- kxdevice mcp`.
- App Store Connect (only when I ask): `kxstore build upload build/MyApp.ipa --json`, `kxstore release --no-submit --json`; never read AuthKey_*.p8.
```

## 4. Inside VS Code

With the KXApp extension, Copilot's agent mode can also use the editor itself: `#kxappContext` (selected device, startup project, configuration), `#kxappBuild` and `#kxappRun` (progress and Problems panel as when you click Run), `#kxappProblems`, `#kxappConsole` (the app's output) and, in a paused debug session, `#kxappThreads`, `#kxappStack`, `#kxappVariables` and `#kxappEvaluate`. *KXApp: Run (no debugger)* builds, installs and launches the app and returns at once, the way an agent runs it; *KXApp: Stop App* ends it.

## 5. Publish to the App Store with kxstore

kxstore is KXApp's App Store Connect command line, installed with KXApp. It uses Apple's public App Store Connect API with an API key (App Store Connect → Users and Access → Integrations → Team Keys), so there is no Apple ID password and no two-factor code and the agent can run it unattended. Every command accepts `--json` and `kxstore exit-codes` lists the exit codes.

```
kxstore login --api-key-file AuthKey_ABC123.json --alias ci     # once; the key is stored encrypted
kxapp build MyApp.xcodeproj -c Release --export app-store --json
kxstore build upload build/MyApp.ipa --wait --json             # Apple validates during the upload
kxstore metadata export --dir metadata-bundle --json           # edit the text files per locale, then:
kxstore metadata import --dir metadata-bundle --json
kxstore screenshot upload --locale en-US screenshots/en-US --json
kxstore review submit --yes --json
```

Or the whole thing from a `kxstore.yaml` written by `kxstore init --bundle-id com.example.app --name "My App"`: `kxstore release --dry-run --json` shows the plan, `kxstore release --no-submit --json` does everything up to App Review, `kxstore release --json` submits too. Each step is idempotent and the run resumes from the failed step.

- `kxstore skill --install user` writes a SKILL.md (rules, exit codes, retry policy, command index) that Claude Code picks up for every project; `kxstore skill --format agents >> AGENTS.md` appends the same for other agents. Projects created with `kxapp project create` already describe the upload and release commands.
- Three things have no API and are done once per app on the App Store Connect website: creating the App record, the privacy labels and accepting agreements. The command reports `capability_not_supported` (exit code 5) and says where to do it; the agent hands that step to you and reruns.
- Keep the `.p8` key out of the agent's context: give it to `kxstore login` once, or set `KXSTORE_API_KEY_ID`, `KXSTORE_API_ISSUER_ID` and `KXSTORE_API_KEY_PATH` in the environment. Decide yourself when to submit: `--no-submit` stops before review, `review submit` needs `--yes`, and a MANUAL release type leaves the final `kxstore version publish` to you.
