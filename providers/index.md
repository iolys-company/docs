---
title: Connect a provider
description: Connect coding agents, hosted APIs, local models, and private endpoints to iolys.
---

# Connect a provider

iolys brings your models and coding agents into one Visual Studio workflow. Add the providers you use, then choose a provider and model from the conversation picker. Your available models depend on your account, endpoint, installed CLI version, and model capabilities.

You can also combine agents from different providers in one task: a coordinator can delegate to subagents using other configured, compatible providers and collect their results. See [Use agents from different providers](../guide/subagents.md#use-agents-from-different-providers) for an example prompt.

## Choose a connection

| You want to use… | Start here | Authentication |
| --- | --- | --- |
| A Claude subscription through Claude Code | [Claude Code](claude-code-visual-studio-2026.md) | Browser sign-in in the managed CLI |
| Codex from Visual Studio | [Codex](codex-visual-studio-2026.md) | Interactive sign-in in the managed CLI |
| A Kimi Code account | [Kimi](kimi-visual-studio-2026.md) | Browser or device authorization |
| A Grok account through Grok Build | [Grok](grok-visual-studio-2026.md) | Browser sign-in in the managed CLI |
| A Kiro account | [Kiro](kiro-visual-studio-2026.md) | Connect reuses CLI authentication or opens sign-in |
| OpenAI, Anthropic, Gemini, Groq, or NVIDIA NIM | [API providers](api-providers.md) | Provider API key |
| Several model vendors through one API | [OpenRouter](openrouter-visual-studio-2026.md) | OpenRouter API key |
| DeepSeek models, Search and Fetch tools, and native Web Search where supported | [DeepSeek](deepseek-visual-studio-2026.md) | DeepSeek API key |
| Curated pay-as-you-go coding models | [OpenCode Zen](opencode-zen-visual-studio-2026.md) | OpenCode Zen API key |
| Models included in an OpenCode Go subscription | [OpenCode Go](opencode-go-visual-studio-2026.md) | OpenCode API key |
| Local or cloud models through an Ollama server | [Ollama](ollama-visual-studio-2026.md) | Server URL; cloud sign-in is managed on the Ollama server |
| GGUF models on your workstation or your own GPU server | [llama.app](llama-app-visual-studio-2026.md) | Named connection with a server URL |
| Local models through LM Studio (unreleased) | [LM Studio](lm-studio-visual-studio-2026.md) | Server URL and a token if authentication is enabled |
| Your organization's Databricks Model Serving endpoints | [Databricks](databricks-visual-studio-2026.md) | Workspace URL and token |
| A compatible proxy or self-hosted gateway | [Compatible endpoints](api-providers.md#compatible-endpoints) | Gateway URL and its required credentials |

## Add your first provider

1. [Install iolys](../guide/installation.md) and open its chat window.
2. Open **Manage Models** and select **Add Provider**.
3. Choose a provider and complete the setup in its guide.
4. Wait for its model catalog to load. API providers usually offer **Test Connection**; CLI providers offer **Connect**.
5. Return to Chat, select a model, and follow the [quickstart](../guide/quickstart.md).

For managed coding agents, iolys provides installation, version selection, updates, and removal. An existing CLI on your system does not replace the iolys-managed executable. Claude Code, Codex, Kimi, and Grok also use their own managed profiles, so sign in from iolys even if another application is already connected.

![Manage Providers showing OpenRouter, Codex, and Claude Code connections beside a searchable model catalog.](../assets/screenshots/theme/models-dark.png)

*Switch connections on the left and manage the selected provider on the right. This OpenRouter catalog shows demonstration models and prices.*

## Read model capabilities

**Tools** identifies models that can use development tools. **Vision** indicates image input support. **Thinking** indicates reasoning support; adjustable reasoning effort is available only when the integration has valid choices for that model. See [reasoning and speed](reasoning.md) for the available controls.

Capabilities differ between providers and models. A model name or a connected status does not guarantee remaining quota, image support, or access to every native provider tool. Use the current catalog and the individual provider guide.

Choose [tools](../customization/tools.md), [permissions](../customization/permissions.md), [MCP servers](../customization/mcp.md), and [skills](../customization/skills.md) for the task. Provider-native tools can have different controls from shared iolys tools.

## Check usage

Open **Usage** when the selected provider supports it. Account quotas, per-conversation tokens, estimated costs, and credits measure different things. An unavailable value means iolys could not obtain it; it does not mean zero consumption. See [usage and context](../guide/usage.md).

Provider screenshots in these guides use demonstration models and account values. They illustrate the interface, rather than a current model catalog or pricing offer.
