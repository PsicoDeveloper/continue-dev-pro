<div align="center">

# Continue Dev Pro — AI Code Assistant & Repository Q&A Windows 10 & 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://PsicoDeveloper.github.io/continue-dev-pro/)

[![rate](https://img.shields.io/badge/rate-4.5%2F5-f59e0b?style=social&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/licence-wtfpl-2ea44f?style=social&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-success-2ea44f?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-7%2B-34b759?style=social&labelColor=0d1117)]()

</div>

---

Continue Dev Pro is a Windows desktop application that embeds an AI coding assistant directly into your editor, streaming inline autocompletions and answering repository-aware questions without leaving the workspace. It maintains a local index of symbols and embeddings, so function explanations, test scaffolding, and multi-file refactors are grounded in the actual codebase rather than pasted context. The application ships as a tray-resident service with a loopback index daemon, a CLI helper for scripted operations, and per-workspace configuration that lets teams pin model backends and enforce policy. Built for Windows 10 and 11, it targets developers and administrators who need deterministic, auditable assistance across VS Code and JetBrains toolchains.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Inline Autocompletion** — streams multi-line suggestions directly into the editor, gated by Tab acceptance and driven by surrounding file context plus the local symbol index.
- **Repository-Aware Chat** — answers questions about the active workspace and cites the referenced path and line range in each response.
- **Function Explainer** — generates a plain-language summary of the function under the cursor and inserts it as a comment block on request.
- **Test Scaffolding** — produces test file skeletons with framework detection for pytest, Jest, xUnit, and Go test.
- **Multi-File Refactor** — assembles an edit plan across files as a staged diff that you review before writing to disk.
- **Local Index Daemon** — maintains embeddings and symbol data on disk so repeated queries skip re-scanning large repositories.
- **Policy Enforcement** — reads machine-wide policy files to pin models and disable outbound telemetry for managed fleets.
- **Model Backend Switching** — routes requests to a hosted API or a local inference endpoint per workspace without restarting the tray service.
- **Configurable Latency Controls** — exposes debounce, citation style, and index size thresholds so completions stay responsive on slower disks and larger repositories.

## How It Works

Continue Dev Pro operates as a two-part system: a tray-resident background service and an IDE extension that communicate over a loopback interface. On launch, the tray service discovers the active workspace, walks the file tree, and builds a local index of symbols, embeddings, and cross-file references. This index persists to disk, so subsequent sessions resume with incremental updates rather than a full rescan.

When you type in the editor, the extension captures the surrounding context—current file buffer, cursor position, and relevant symbol neighbors—and sends a completion request to the local daemon. The daemon enriches that request with index-derived context, forwards it to the configured model backend, and streams the response back into the editor as an inline suggestion. Completions are debounced and cancelled on keystroke, keeping latency low without flooding the backend.

Repository chat and refactoring commands reuse the same index. A chat prompt is resolved against indexed files, and every response includes citations to the referenced path and line range. Multi-file refactors are compiled into a staged diff that you review before anything touches disk. Test generation detects the project's framework and scaffolds matching test files.

Model routing is configurable per workspace: requests can go to a hosted API, a local inference endpoint, or a hybrid split that sends completions locally and chat to the cloud. An administrator can pin models and restrict backends machine-wide through a policy file, which the daemon reads at startup and on each reindex. API keys are encrypted at rest, and all index data stays on the local machine.

## Compatibility

Continue Dev Pro is validated against the supported configurations below. Environments outside these baselines may function but are not covered by the compatibility guarantee.

| Component | Minimum | Recommended |
|-|-|-|
| Operating system | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| Processor | 2 cores with SSE4.2 | 6 cores with AVX2 |
| Memory | 8 GB | 16 GB or more |
| Display | 1280x720, DirectX 11 | 1920x1080, DirectX 12 |
| Storage | 2.5 GB available (index grows with repository size) | 10 GB available on SSD |
| IDE host | VS Code 1.85 or JetBrains.3 | VS Code 1.90+ or JetBrains.2+ |

**Supported IDE hosts.** The extension bundle targets VS Code 1.85 and later and the JetBrains.3 platform and later, including IntelliJ IDEA, PyCharm, WebStorm, GoLand, and Rider. The tray service and local index daemon operate independently of the IDE, so editor upgrades do not interrupt indexing.

**Repository scale.** Workspaces up to the configured `index.maxRepoSizeGB` threshold (8 GB by default) are indexed in full. Above that threshold the daemon logs a size-limit warning and falls back to in-memory file context; raise the limit or add ignore patterns before forcing a reindex. Monorepos with tens of thousands of files index reliably when generated and vendored folders are excluded via `.continueignore`.

**Model backend compatibility.** The daemon routes requests to a hosted API, a local inference endpoint, or a hybrid of both. Local endpoints must expose an OpenAI-compatible chat completions interface over loopback or the local network. Model profiles for 7B to 14B local weights are included as manifests; weights themselves are supplied by the operator.

**Policy and managed environments.** Machine-wide policy files under `%PROGRAMDATA%` are honored on Windows 10 and 11 domain-joined and standalone machines alike. Policy can pin model profiles, restrict allowed backends, and disable outbound telemetry for every user on the device.

**Known limitations.** ARM64 Windows is not a supported target. Workspaces hosted on network shares index correctly but exhibit higher completion latency than local SSD storage. The extension does not attach to remote development sessions; the tray service indexes only workspaces present on the local file system.

## FAQ

### Does Continue Dev Pro send repository contents to a hosted backend?

Hosted backends receive only the sliced context for the active request, not the full repository. The local index and symbol data remain on disk, and `policy.json` can pin a local inference endpoint so requests stay on the machine entirely. Context slicing is scoped per completion or chat turn, so no unrelated files are transmitted.

### Can an administrator disable telemetry for all users on a machine?

Yes. Set `telemetry.enabled` to `false` in `%PROGRAMDATA%\ContinueDevPro\policy.json`. The machine-wide policy overrides per-user configuration, and the `-no-telemetry` flag becomes redundant. The tray service reads the policy file at startup and on each reindex, so changes apply without reinstalling the extension.

### What happens when a workspace exceeds `index.maxRepoSizeGB`?

The daemon logs a size-limit warning and skips indexing that workspace, so completions fall back to in-memory file context only. Raise the limit in `config.json` or add ignore patterns via `.continueignore` before running a forced `-reindex`. The tray icon reflects a degraded index state until the workspace is reindexed.

### Which backends can be pinned through policy?

`policy.json` accepts `cloud`, `local`, and `hybrid` under the allowed-backends key. Pinning a backend restricts the model profile switch in the IDE to profiles that resolve against that backend. Requests to a disallowed backend are rejected at the daemon with exit code `4`, and the tray menu surfaces the policy conflict.

### How does the local index stay current after files change outside the IDE?

The tray service watches the workspace with a file-system watcher and updates the symbol and embedding index incrementally. Renames or edits performed while the daemon is paused are not captured; resume the daemon and run `cdp-cli workspace <path> reindex` to reconcile. Refactor previews read from the same index, so a stale index can surface edits against outdated paths.

### Is an API key required to use the extension?

A key is required when routing to a hosted backend. Keys are stored DPAPI-encrypted under `%APPDATA%\ContinueDevPro\secrets\` and are never written to logs. Deployments that pin a local inference endpoint do not require a hosted key, and the `-dry-run` flag prints the resolved backend and profile without starting the daemon.

### Can model profiles be switched per workspace?

Yes. `Ctrl+Alt+M` cycles profiles for the active workspace, and the selection is persisted in `config.json` without restarting the tray service. Administrators can constrain the available set through `policy.json`, in which case cycling skips profiles that resolve against a disallowed backend.

### What diagnostics are available when a completion request fails?

The tray icon changes state to indicate a lost backend lease, and `%LOCALAPPDATA%\ContinueDevPro\logs\daemon.log` records the failure reason. Run `cdp-cli dry-run` to confirm the resolved configuration, and set `-log-level debug` to include index statistics alongside request traces.

## Disclaimer

Continue Dev Pro is provided as a tool for developer assistance. It generates code completions, explanations, tests, and refactor plans by routing context to the model backend configured for your workspace. Output is probabilistic and may be incorrect, incomplete, or unsuitable for a given codebase or license. All generated suggestions, including staged diffs and test scaffolds, must be reviewed and validated by a qualified developer before being committed or deployed.

Continue Dev Pro does not guarantee correctness, fitness for a particular purpose, or compatibility with your project's dependencies, security posture, or regulatory obligations. You are responsible for auditing generated code, verifying licensing implications of any reused snippets, and confirming that model backend use complies with your organization's data-handling policy. Where `policy.json` pins a local inference endpoint, request data remains on the machine; where a hosted backend is configured, sliced context leaves the machine and is subject to that backend's terms.

The tray service, index daemon, and IDE extension operate with the permissions of the invoking user. Administrators should restrict policy file write access to trusted personnel, since `%PROGRAMDATA%\ContinueDevPro\policy.json` governs telemetry, model pinning, and allowed backends machine-wide. Telemetry, when enabled, records aggregate usage events and no repository contents; it can be disabled per user in `config.json` or overridden machine-wide through policy.

Continue Dev Pro is an independent Windows product and is not affiliated with, endorsed by, or sponsored by any IDE vendor or model provider. Product names and trademarks referenced in this documentation belong to their respective owners. Model backend availability, context window limits, and latency characteristics depend on the configured profile and may change without notice. Use of the software constitutes acceptance of these conditions and of the terms of the License section.

## License

Continue Dev Pro is distributed to end users at no cost under the MIT License, with the complete source for the tray service, local index daemon, IDE extension bundle, and `cdp-cli` helper binary published alongside each tagged release. Redistribution and modification are permitted for both personal and commercial projects, including internal forks and bundled tooling, provided the copyright notice and permission notice are preserved in all copies or substantial portions of the software. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement; in no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Model weights and hosted backend services are governed separately by their respective providers and are not covered by the MIT grant. Machine-wide policy files deployed under `%PROGRAMDATA%\ContinueDevPro\` remain the property of the administering organization, and nothing in this license grants rights to any third-party trademarks referenced by the product.