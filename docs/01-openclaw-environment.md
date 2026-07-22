# OpenClaw Learning Environment

## 1. Goal

Install, build, configure, and run OpenClaw in an isolated local environment, then verify its basic conversation and tool-use capabilities.

OpenClaw is studied as the runtime and computer-control foundation for the `zhinao-agent` project. Its source code remains in a separate repository and is not copied into `zhinao-agent`.

## 2. Completion Status

- [x] Confirm system requirements
- [x] Install the required Node.js version
- [x] Install pnpm
- [x] Fork and clone OpenClaw
- [x] Install project dependencies
- [x] Build the OpenClaw runtime
- [x] Build the Control UI
- [x] Configure a model provider
- [x] Complete a local conversation test
- [x] Start the local Gateway
- [x] Open the Control UI
- [x] Complete a Gateway conversation test
- [x] Complete an exec tool-use test
- [x] Record encountered problems and solutions

## 3. Environment

- Operating system: Windows 11
- Node.js: `24.15.0`
- Git: `2.55.0.windows.2`
- Package manager: pnpm
- OpenClaw: `2026.7.2`
- Configured model: `deepseek/deepseek-v4-flash`
- Main project repository: `FGggkk/zhinao-agent`
- OpenClaw fork: `FGggkk/openclaw`
- OpenClaw local path: `D:\projects\open-source\openclaw`

Git symbolic-link support was enabled with:

```powershell
git config --global core.symlinks true
```

Windows Developer Mode was also enabled to support workspace links.

## 4. Repository Separation

The repositories are kept separate:

```text
C:\Users\FGggkk\OneDrive\Desktop\zhiN
└── zhinao-agent

D:\projects\open-source\openclaw
└── OpenClaw source code
```

The OpenClaw source repository is used for learning, running, and source-code analysis.

The `zhinao-agent` repository stores project documentation, architecture decisions, learning notes, and future self-developed modules.

## 5. Installation and Build

The following commands completed successfully in the OpenClaw repository:

```powershell
pnpm install
pnpm build
pnpm ui:build
```

The Control UI build completed successfully and verified the generated UI sidecars.

The initial OpenClaw setup was started with:

```powershell
pnpm openclaw setup
```

The model provider and API configuration were completed during this setup process.

API keys and private OpenClaw configuration are stored outside the Git repository under:

```text
C:\Users\FGggkk\.openclaw
```

No API key or private configuration is stored in `zhinao-agent`.

## 6. Stable Gateway Startup Method

The Windows Scheduled Task service was registered, but it did not remain consistently reachable during testing.

The current stable startup method is foreground mode:

```powershell
cd D:\projects\open-source\openclaw
node openclaw.mjs gateway --port 18789 --verbose
```

Successful startup indicators include:

```text
[gateway] ready
[heartbeat] started
```

The terminal remains occupied while the Gateway is running. This is expected behavior.

## 7. Gateway Verification

A second terminal is used to verify the Gateway:

```powershell
cd D:\projects\open-source\openclaw
pnpm openclaw gateway probe
```

Successful result:

```text
Reachable: yes
Connect: ok
Local loopback ws://127.0.0.1:18789
```

A warning about missing `operator.read` scope may limit diagnostic information, but it does not mean that the Gateway connection failed.

## 8. Control UI

The browser Control UI is opened with:

```powershell
pnpm openclaw dashboard
```

Local address:

```text
http://127.0.0.1:18789/
```

The configured model successfully responded through the complete path:

```text
Control UI
→ Gateway
→ Agent Runtime
→ Model Provider
→ Gateway
→ Control UI
```

## 9. Validation Results

### 9.1 Conversation Test

The model successfully answered a request asking for its current model name.

Reported model:

```text
deepseek/deepseek-v4-flash
```

### 9.2 Tool-Use Test

The agent was asked to invoke the terminal or exec tool and run the following read-only command:

```powershell
git --version
```

The tool call completed successfully and returned:

```text
git version 2.55.0.windows.2
```

This confirms that OpenClaw can both communicate with the configured model and invoke a local execution tool.

## 10. Problems Encountered

### 10.1 Corepack Permission Error

`corepack enable pnpm` initially failed with an `EPERM` error while writing into the Node.js installation directory.

It was resolved by using an Administrator PowerShell session.

### 10.2 pnpm Workspace Links

The first dependency installation caused workspace links under nested `node_modules` directories to appear as Git changes.

The repository was cloned again after enabling symbolic-link support. Generated dependency links must not be committed.

### 10.3 Git Reset and Junction Link

A previous `git reset --hard` operation followed a pnpm-created junction and became stuck on an internal `.git/index.lock` file.

The safer approach is to restore only explicitly identified files rather than resetting the whole repository.

### 10.4 Windows Scheduled Task Gateway

The registered Scheduled Task sometimes showed a running process without a healthy Gateway connection, or exited shortly after startup.

Foreground Gateway mode was verified as stable and is currently used for development and testing.

## 11. Daily Startup Workflow

Terminal 1:

```powershell
cd D:\projects\open-source\openclaw
node openclaw.mjs gateway --port 18789 --verbose
```

Terminal 2:

```powershell
cd D:\projects\open-source\openclaw
pnpm openclaw gateway probe
pnpm openclaw dashboard
```

To stop OpenClaw:

1. Close the browser Control UI.
2. Return to Terminal 1.
3. Press `Ctrl+C`.

The following commands do not need to be repeated during normal startup:

```powershell
pnpm install
pnpm build
pnpm ui:build
pnpm openclaw setup
```

They are only required when dependencies, source code, build outputs, or configuration need to be updated.

## 12. Acceptance Criteria

- [x] OpenClaw builds successfully
- [x] A configured model responds normally
- [x] The Gateway is reachable through local loopback
- [x] The Control UI loads successfully
- [x] At least one conversation succeeds
- [x] At least one tool call succeeds
- [x] The setup and startup process is documented
- [x] Known Windows issues and solutions are recorded

## 13. Conclusion

OpenClaw has been successfully installed, built, configured, and validated.

It can provide the following capabilities for the future `zhinao-agent` project:

- Gateway and runtime infrastructure
- Model-provider integration
- Browser-based Control UI
- Local tool execution
- Plugin and extension architecture
- Agent session management

The next learning stage is to run and study Hermes Agent, focusing on personality, long-term memory, autonomous planning, and learning-related mechanisms.