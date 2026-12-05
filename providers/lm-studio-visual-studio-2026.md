---
title: Local AI with LM Studio in Visual Studio 2022 and 2026
description: Connect an LM Studio server to iolys, start a chat with an installed model, and manage loaded instances and context length.
---

# Local AI with LM Studio in Visual Studio 2022 and 2026

*Unreleased in iolys.*

With LM Studio running on your workstation, iolys can send your prompt and conversation context to a model running on that same machine. Use **Manage Models** to connect to the server and choose which models to keep in memory.

<p><a class="doc-button" href="https://marketplace.visualstudio.com/items?itemName=iolys.iolys-visual-studio">Install iolys for Visual Studio <span aria-hidden="true">→</span></a></p>

## Connect and run your first model

1. Install LM Studio 0.4.0 or later and open it. Use **Discover** in LM Studio to find and download a chat model, or import a model you already have. [Download LM Studio](https://lmstudio.ai/download) · [Find models in Discover](https://lmstudio.ai/docs/app/basics/download-model)
2. In LM Studio, open **Developer** and turn on **Start server**. Keep the API server running while you chat. Its default address is `http://localhost:1234`. [LM Studio API server](https://lmstudio.ai/docs/developer/rest/quickstart)
3. In the iolys chat model picker, open **Manage Models → Add Provider → LM Studio**. Enter an **Instance name** such as `local`. Set **Server URL** to `http://localhost:1234` or use the address shown in LM Studio if you changed the port.
4. If **Require Authentication** is enabled in LM Studio, create a token under **Developer → Server Settings → Manage Tokens** and paste it into **API token (optional)**. Otherwise, leave the field blank. Select **Create**. [LM Studio authentication](https://lmstudio.ai/docs/developer/core/authentication)

   ![Configure LM Studio in Manage Providers showing Local as the instance name, http://localhost:1234 as the server URL, and an empty optional API token field](../assets/screenshots/lm-studio/add-provider.png)

   *Example local connection with authentication disabled. The token field is blank in this example.*

5. Check **Installed models**. You can connect with an empty list. After adding a model in LM Studio, select **Refresh** in iolys to update the list.
6. Return to Chat, open the model picker, and select the installed model under your LM Studio connection. Send a short message such as `What does async/await do in C#? Give a two-sentence explanation.` The first reply can take longer if the model needs to load.

If the connection fails, check that the server is running and that its address matches **Server URL**. If LM Studio rejects the token, update it in the provider panel and select **Connect**.

## Manage installed models and loaded instances

An **installed model** has its files on disk and appears in the chat picker. A **loaded instance** is a copy running in memory with its own identifier and context length. LM Studio can have several instances of the same installed model. The memory list shows a separate row for each loaded instance, with its identifier and context length when reported.

Open the provider in **Manage Models** or select **LM Studio** in the toolbar of a conversation using that provider.

![LM Studio Installed models showing Qwen3 8B loaded at 32,768 and 4,096 tokens, an unloaded Gemma 3 4B model, and the Refresh, Load, and Unload buttons](../assets/screenshots/lm-studio/installed-models.png)

*This example shows two Qwen3 8B instances in memory and Gemma 3 4B installed on disk. The 8,192 in **Context (optional)** is a request for the next **Load**.*

| Command | What it does |
| --- | --- |
| **Refresh** | Reads the server's current inventory. Use it after downloading, loading, or unloading a model in LM Studio. |
| **Load** | Loads the selected model or reuses an instance with the requested context length. With a loaded row selected, enter a context length to enable **Load**. |
| **Unload** | Frees the memory used by the selected loaded instance. The model files stay on disk and the model remains selectable in Chat. |

The chat picker lists each installed model and its loaded instances. To use a specific instance, choose its alias and check its context length. If you choose the installed model, iolys prefers the instance you last loaded manually for that model in iolys. It then falls back to the instance whose identifier matches the model key, or the first by identifier. The same instance handles the whole turn, including follow-up requests after tool calls. If the selected alias is gone, refresh the list and choose an available instance or select the installed model again.

The Visual Studio chat memory panel disables **Unload** during a turn. iolys also refuses to unload an instance from **Manage Models** while any Visual Studio or web chat turn is using it, including while a tool runs. You can unload the instance from iolys after the last turn ends. Unloading it directly in LM Studio can interrupt a turn.

## Choose a context length

**Context (optional)** sets the size of the model's working window in tokens when you select **Load**. A larger window can hold more of the conversation and usually uses more RAM or VRAM. Enter a positive whole number within the model's limit, such as `8192` for a model that supports it, or leave the field blank to use LM Studio's settings.

To use a different context length, enter the new value and select **Load**, then choose the corresponding instance in Chat. iolys reuses a matching instance if one is already loaded. The **Loaded** row shows the length LM Studio applied when the server reports it. The chat context ring uses the effective length of the instance serving the turn. See [Files, images, and context](../guide/context.md) for how to read the ring.

If LM Studio reports insufficient memory, unload an unused instance or try a smaller context length. Automatic context compaction for LM Studio is planned for a follow-up.

## Let the first message load the model

You can send a message to an installed model while it is **Unloaded**. If **Just in Time Model Loading** is enabled and LM Studio exposes the model for chat, LM Studio loads it when the request arrives. Its server settings can unload idle JIT instances or keep only the most recently used JIT model in memory. The context limit may appear as unknown until iolys identifies the loaded instance after the response begins. [LM Studio server settings](https://lmstudio.ai/docs/developer/core/server/settings)

If LM Studio does not expose the unloaded model for chat, as when JIT is off, iolys checks for a newly loaded instance and requests a load if it still needs one. Use **Load** with **Context (optional)** to choose the context before the first message.
