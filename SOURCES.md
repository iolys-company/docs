# Documentation source map

Initial source review: 2 October 2026. Paths below refer to the local `vs_assistant` source repository unless stated otherwise. They are maintenance references, not public site links. Only the explicitly included Markdown folders in `docfx.json` become website content.

| Documentation area | Existing Markdown sources |
| --- | --- |
| Introduction, installation, quickstart | `docs/marketing/Product Features.md`, `docs/marketing/visual-studio-marketplace.md`, `docs/brand.md` |
| Conversations, context, review, settings | `docs/chat_reading.md`, `docs/session_persistence.md`, `docs/review-prompt.md`, `docs/marketing/Product Features.md` |
| Parallel workspaces | `docs/marketing/Product Features.md`, `docs/visual_studio_instance_notifications.md` |
| Subagents | [PR #312](https://github.com/iolys-company/iolys/pull/312), `docs/subagent-orchestration.md`, collaboration tools, server orchestration, Agents/settings/history/statistics UI at `fbabd40e84bff88545f460370951c0d576e966b5` |
| Provider guides | `docs/provider/{claude_code,codex,kimi,kiro,grok,openrouter,opencode_go,databricks}/README.md`, `docs/ollama_provider.md` |
| Reasoning, speed, usage | `docs/provider/reasoning_effort.md`, `docs/provider_service_tiers.md`, `docs/provider_model_capabilities.md`, provider guides |
| Native tools and provider differences | `docs/tools/native_tools_by_provider.md`, `docs/tools/{claude,codex,kimi,kiro,grok}_tools.md`, `docs/tools/deepseek_web_search.md`, `docs/tools/databricks_web_search.md` |
| Tool catalog and permissions | `docs/tools/iolys_tools.md`, `docs/tools/git_command_classification.md`, `docs/tools/github_command_classification.md`, current tool registration and UI |
| Skills and custom agents | `docs/SHARED_SKILLS_SPEC.md` checked against shipped parsers/UI, `docs/marketing/Product Features.md`, current agent-profile parser and creator skill |
| MCP | `docs/tools/mcp_servers.md`, current configuration dialog and execution-policy code |
| Privacy and troubleshooting | `docs/backend-enrollment.md`, `docs/backend-snapshots.md`, `docs/send-diagnostics.md`, `docs/session_persistence.md` |

The proposed steering synchronization in `docs/SHARED_STEERING_SPEC.md` is not described as a shipped feature. Product Features' old fixed tool counts are omitted because the current tool catalog has changed. Installation supports Visual Studio 2022 and 2026 on 64-bit Windows, as confirmed by the product maintainer on 1 November 2026.

The brand palette and logo come from `Iolys.PublicWebSite/src/Iolys.PublicWebsite/wwwroot/css/site.css`, `img/brand-lab/13-code-compass-128.webp`, and `favicon.ico`. The header wordmark follows that website's `Pages/Shared/_Layout.cshtml` and `wwwroot/css/themes/iolite-sun.css`: the compass replaces the "o", with monospace lettering and an offset shadow. Screenshots from `vs_assistant` preserve their source-relative paths beneath `assets/`. The DeepSeek guide also draws on `Iolys.PublicWebSite/docs/deepseek-provider-page.md`; its images are copied from that website's `wwwroot/img/providers/deepseek/` to `assets/docs/provider/deepseek/img/`. Screenshots are illustrative and may show earlier model names or menu arrangements.

The visual walkthroughs reuse inspected screenshots from `vs_assistant/docs/images/`, `docs/screenshots/`, `docs/provider/`, and `screenshots/`. The Codex speed selector at `assets/website/codex-fast-mode.png` comes from `Iolys.PublicWebSite/src/Iolys.PublicWebsite/Content/Posts/2026/iolys-september-update-1-agents-codex-speed-mode/images/codex-fast-mode.png`. Images are copied unchanged; captions identify demonstration data and provider-specific examples. The SVGs in `assets/diagrams/` are explanatory diagrams authored for these guides, based on the workflows described in the source map above; they are not interface screenshots.

The GIF at `assets/diagrams/agent-creator-workflow.gif` is an illustrated example authored for the custom-agents guide, based on `vs_assistant/src/Iolys.VisualStudio.Server/BuiltInSkills/agent-creator/SKILL.md` and the verified skill-picker workflow. It shows the request, scope and tool choices, a sample generated definition, and selection for a new conversation. It is explicitly labeled as an illustration, not a screen recording. Regenerate it with `scripts/render-agent-creator-demo.py` using Python, Pillow, and the Windows Segoe UI and Consolas fonts. The same GIF is copied to `vs_assistant/docs/marketing/marketplace-images/agent-creator-workflow.gif` for the source documentation.

## OpenCode Zen (October 4, 2026)

- Extension: `src/Iolys.Core/Providers/OpenCode/OpenCodeProvider.cs`, `OpenCodeZenModels.cs`, `OpenCodeZenPricing.cs`, `OpenCodeGoogleApiClient.cs`; `docs/provider/opencode_zen/README.md` and its demonstration captures.
- [Official Zen documentation](https://opencode.ai/docs/zen/) and [models.dev API](https://models.dev/api.json), provider `opencode`.
- [OpenCode source revision 907b3bc](https://github.com/anomalyco/opencode/tree/907b3bc518fa48e90e8ec24dd327d13eee71c36c).

## Ollama (October 5, 2026)

- User workflows and capabilities: `docs/provider/ollama/README.md`, `docs/ollama_provider.md`, and `screenshots/ollama-model-memory/README.md`.
- Connection labels checked against `src/Iolys.VisualStudio/Chat/ManageModels/ManageModelsWindow.xaml` and `src/Iolys.VisualStudio/Providers/Ollama/ManageModels/OllamaModelsPanel.xaml`.
- Dark-only screenshots copied unchanged from `docs/provider/ollama/img/` to `assets/docs/provider/ollama/img/`: connection, download progress, model picker, custom context, reasoning levels, memory tools, vision chat, performance tooltip, and installation error.
- Memory popup copied unchanged from `screenshots/ollama-model-memory/Dark-600-popup.png` to `assets/screenshots/ollama-model-memory/`. All captures render production WPF controls with offline demonstration data; captions do not present them as live model results or performance benchmarks.

## Workflow additions (October 17, 2026)

- DeepSeek standalone tools and the estimate applied by iolys: [PR #284](https://github.com/iolys-company/iolys/pull/284), `docs/tools/deepseek_web_search.md`, and `src/Iolys.Core/Providers/DeepSeek/DeepSeekModelPricing.cs` at revision `3348268aad8eb9f2d562120e96fc789da9547bc8`. The per-request amount is described as an iolys estimate; promotional API billing remains subject to the provider's account record.
- Title bar Chat entry point: [PR #272](https://github.com/iolys-company/iolys/pull/272).
- External `run_cli` working directories and approval scope: [PR #270](https://github.com/iolys-company/iolys/pull/270).
- Managed commit amendment and remote branch deletion: [PR #273](https://github.com/iolys-company/iolys/pull/273) and [PR #268](https://github.com/iolys-company/iolys/pull/268).
- Compact tool-call hover previews: the separate tooltip change in [PR #278](https://github.com/iolys-company/iolys/pull/278).

## OpenCode reasoning, usage, and tools (October 21, 2026)

- Effort choices and defaults checked against `src/Iolys.Core/Providers/OpenCode/OpenCodeModels.cs` and `OpenCodeZenModels.cs` in `vs_assistant`. The guides show examples of integration profiles, not a permanent available-model catalog.
- Account counters, context, tool forwarding, and conditional costs checked against `OpenCodeProvider.cs`, `OpenCodeOpenAiProvider.cs`, `OpenCodeZenPricing.cs`, and `docs/provider/{opencode_go,opencode_zen}/README.md`.
- Go's `conversation-tools.png` and `usage-limit.png` are unchanged copies of the extension's WPF demonstration captures. Existing `reasoning-level.png` is now displayed in the Go guide alongside context and usage captures.
- Zen's updated `reasoning-level.png` comes from `Iolys.PublicWebSite/src/Iolys.PublicWebsite/wwwroot/img/providers/opencode-zen/`. It was rendered from real WPF controls using the website's `tools/opencode-zen/render-reasoning.ps1`, with the six GPT-6 Luna choices verified against the implementation. The existing Zen context capture is now displayed in the guide. All captures use demonstration data and make no live account, provider, or billing claim.
- Native-tool boundaries checked against the extension integration and the official [OpenCode built-in tools](https://opencode.ai/docs/tools/) and [hosted web search](https://opencode.ai/v2/docs/console/websearch/) documentation. These upstream services are not enabled by the iolys Go/Zen API-key connections.

## Documentation consistency review (October 29, 2026)

- PowerShell 7 and Kiro sign-in checked against the local release article `Iolys.PublicWebSite/src/Iolys.PublicWebsite/Content/Posts/2026/iolys-october-update-4-grok/en.md` and the extension implementation, rather than the outdated setup instructions in this site.
- Shell runtime preparation, UTF-8 output, profile isolation, and failure behavior: `src/Iolys.Core/Tools/Shell/PowerShellRuntime.cs`, `src/Iolys.VisualStudio.Server/Interactions/ServerPowerShellRunner.cs`, and `docs/tools/iolys_tools.md`. Updated the tools catalog, setup requirements, and troubleshooting together.
- Kiro authentication reuse, interactive login, and manual fallback: `src/Iolys.Core/Providers/Kiro/KiroProviderManager.cs`, `tests/Iolys.Core.UnitTests/Providers/Kiro/KiroProviderManagerLoginTests.cs`, and `docs/provider/kiro/README.md`.
- External repository context: `src/Iolys.Core/Tools/RunCli/RunCliTool.cs` and `src/Iolys.Core/Tools/Shell/Cli/ManagedCliCommandTool.cs`. Aligned the Git/GitHub guide with the existing external-`workdir` documentation.
- Explicit custom-agent preapprovals and their remaining restrictions: `src/Iolys.Core/Agents/AgentIntegrationPolicy.cs`, `src/Iolys.Core/Tools/Infrastructure/RepositoryWritePolicy.cs`, `src/Iolys.Core/Tools/Infrastructure/ToolPermissionService.cs`, and `docs/tools/iolys_tools.md`. Clarified agent grants separately from saved conversation grants.
- Reviewed the provider guides and shared installation, context, usage, permissions, skills, MCP, and review guidance for conflicting instructions. Corrected the permissions page's change-review destination. No fixed provider total is published in this documentation; the overview and both LLM discovery files list Grok alongside the other documented routes.

## Subagents (November 1, 2026)

- Explicit selection and removal of hidden preferences checked against [PR #312](https://github.com/iolys-company/iolys/pull/312) at revision `a8c6ba83`: `ChatPreferencesDataAccess`, `ChatSessionService.Collaboration`, `ChatModePromptHelper`, and `CollaborationTool`. Legacy defaults/guidance are ignored and cleared on settings saves; clients send only visible settings. Coordinator guidance passes its current provider/model/effort/tier explicitly by default, discovers task-appropriate alternatives when asked, and uses advertised accelerated tiers when Fast is requested and compatible with cost constraints. The server validates selections rather than ranking models; unsupported effort/tier IDs are rejected.

- [PR #312](https://github.com/iolys-company/iolys/pull/312), reviewed at head `fbabd40e84bff88545f460370951c0d576e966b5`.
- Default enablement confirmed by the product maintainer on 1 November 2026: subagents are enabled by default. This supersedes the disabled-by-default behavior described in the reviewed PR revision.
- Workflow and limits checked against `docs/subagent-orchestration.md`, `src/Iolys.Core/Tools/Collaboration/CollaborationTool.cs`, and `src/Iolys.VisualStudio.Server/Sessions/ChatSessionService.Collaboration.cs`, including standard/Explorer profiles, native-tool compatibility, inherited restrictions, capacity, follow-ups, and cancellation.
- Expanded `reference/tools.md` against the collaboration schemas and server implementation at `629d97adccb0a34161acae77493fec411c5e7bd0`: required/optional inputs, profile IDs, text limits, pagination, inbox cursors, retry keys, addressing scope, and permission resolution. Compared the published page and the base tool registrations on `develop` at `bd898d50`.
- UI labels checked against `src/Iolys.VisualStudio/Chat/Agents/{AgentsWindow,SubagentSettingsWindow}.xaml`, their view models, and `ChatToolWindowControl.xaml`. History and read-only child conversations checked against the server/session changes and history UI. Web settings route checked against the implementation guide and `src/Iolys.Web/Pages/SubagentSettings.razor`.
- Usage scope and timing checked against the PR's statistics calculator and `src/Iolys.VisualStudio/Chat/Stats/{SessionStatsWindow.xaml,SessionStatsViewModel.cs}`. Updated against revision `5ff2f72e`: estimated savings count independent-branch overlap and exclude parent/child overlap as possible waiting. The guides distinguish sequential and parallel tasks, explain conservative undercounting, and identify older screenshots that predate this correction.
- Two-level delegation checked against [PR #312](https://github.com/iolys-company/iolys/pull/312) at revision `9672c1c7`: the root coordinator alone is offered spawning, and the server rejects child calls even for custom profiles. Existing deeper histories, statistics and deletion behavior remain supported. Guides and the tool reference describe coordinator plus direct children; the earlier nested screenshot is explicitly identified as legacy behavior.
- `subagent-settings.png` and `session-statistics-dark.png` copied unchanged from the PR revision's `screenshots/` into `assets/screenshots/subagents/`. Inspected for private data; captions identify sample models, settings, and timing.
- The Agents captures were regenerated in the source worktree with English demonstration names using `build/Render-AgentsWindow.ps1`, which loads the current production `AgentsWindow.xaml` and theme resources with offline data. Both `screenshots/agents-window.png` and `screenshots/agents-window-light.png` were updated there; the dark capture is copied unchanged into this site's `assets/screenshots/subagents/agents-window.png`. The captures show the current Stop controls, hierarchy, and conversation links; they do not depict live provider work.

## llama.app (November 26, 2026)

- The local and remote chat workflow, GGUF downloads, instance selection, memory controls, and model capabilities follow [the provider guide at the reviewed revision](https://github.com/iolys-company/iolys/blob/519cae2a361dedde5ddd3ce7581819732ad2966c/docs/provider/llama_app/README.md). [PR #401](https://github.com/iolys-company/iolys/pull/401) was open and targeted Iolys 2026 November Update 3. The latest published release at review time was [November Update 2 Hotfix 8](https://github.com/iolys-company/iolys/releases/tag/v2026.11.2.08000).
- `assets/screenshots/llama-app/hugging-face.png` is an unchanged copy of `screenshots/llama-app/hugging-face.png` from the provider worktree. It shows the Hugging Face tab rendered from the WPF control with demonstration data.
- Vision badge sources and effort discovery were checked against `LlamaAppHubCatalog.cs`, `LlamaAppProvider.cs`, and `LlamaAppProviderTests.cs` on `jgi/llama-app`. The screenshot question is a suggested prompt. End-to-end image analysis with a real model remains unverified.
- `installed-models.png` and `chat-memory.png` are unchanged copies from `Iolys.PublicWebSite/src/Iolys.PublicWebsite/wwwroot/img/providers/llama-app/`. They show example model states on the local and office-gpu connections.

## llama.app reply timing and model management (November 27, 2026)

- Checked the final [provider guide from PR #401](https://github.com/iolys-company/iolys/blob/b509e5f5ba2ad40cc4672589e01a3d66f38b9dac/docs/provider/llama_app/README.md) against the merged implementation. [November Update 3](https://github.com/iolys-company/iolys/releases/tag/v2026.11.3.00000) includes that revision. The final implementation reads context presets and memory estimates from the router.
- Footer labels and timing boundaries follow `ChatPerformanceFormatter`, `LlamaAppProvider` and `OpenAiCompatibleProvider`. The illustrated tooltip reuses the existing Ollama demonstration capture of the shared chat footer. Transfer speed and remaining time follow `DownloadEstimate`.

## LM Studio (December 5, 2026)

- Provider setup, instance selection, and unload behavior follow the [specification](https://github.com/iolys-company/iolys/blob/5fa80d71a3b08d127f9d02aa1d1aece780dffc8e/spec/lm-studio-provider.md) and [implementation](https://github.com/iolys-company/iolys/commit/5fa80d71a3b08d127f9d02aa1d1aece780dffc8e). The revision supports explicit alias selection, prefers the instance last loaded manually for the installed-model selection, and protects active Visual Studio and web turns from iolys unload requests. Automatic context compaction is planned for a second PR.
- [PR #412](https://github.com/iolys-company/iolys/pull/412) was open as a draft. The latest published version was [November Update 3 Hotfix 1](https://github.com/iolys-company/iolys/releases/tag/v2026.11.3.01000).
- `assets/screenshots/lm-studio/add-provider.png` and `installed-models.png` are off-screen renders of the compiled WPF controls from revision `5fa80d71`, using iolys theme resources and demonstration data. They show the connection form and two loaded instances in the model inventory.
