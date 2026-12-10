<div align="center">

<img src="assets/logo.png" alt="OAICopilot Logo" width="120" height="120">

# OAI Compatible Provider for Copilot

**A VSCode extension to use OpenAI/Ollama/Anthropic/Gemini API Providers in GitHub Copilot Chat** 🔥

English | [简体中文](README.zh-CN.md)

</div>

[![GitHub Release](https://github.com/Sheng-Qi/oai-compatible-copilot/actions/workflows/github-release.yml/badge.svg)](https://github.com/Sheng-Qi/oai-compatible-copilot/actions/workflows/github-release.yml)
[![License](https://img.shields.io/github/license/JohnnyZ93/oai-compatible-copilot?color=orange&label=License)](https://github.com/JohnnyZ93/oai-compatible-copilot/blob/main/LICENSE)

> [!IMPORTANT]
> This fork uses extension ID `custom.custom-oai-copilot` and model vendor `custom-oaicopilot`. It retains the `oaicopilot.*` settings namespace, but migrating from upstream may require re-entering API keys and reselecting models. Disable the upstream extension if both are installed to avoid conflicting settings.

## Fork Releases

Download the latest VSIX from [this fork's Releases page](https://github.com/Sheng-Qi/oai-compatible-copilot/releases), then install it with:

```bash
code --install-extension ./custom-oai-copilot-v0.6.0.vsix --force
```

For Remote SSH, install the VSIX in the remote window as well, or use **Extensions: Install from VSIX...** and select the remote target. Reload VS Code after installation.

### Differences from upstream

- Suppresses full replay of already emitted OpenAI Responses delta sequences in Agent mode.
- Buffers only a possible replay prefix; if the sequence diverges or ends early, the buffered text is emitted unchanged.
- Adds model proxy/timeout settings, optional OpenCode compatibility and Fast-tier routing, and model-list refresh for VS Code's native local BYOK bridge.
- Does not include the earlier experimental cumulative-snapshot handling.

### Creating a GitHub Release

The `github-release.yml` workflow builds the VSIX, generates a SHA-256 checksum, and creates a GitHub Release whenever a `v*` tag is pushed:

```bash
git switch main
git pull --ff-only
git tag -a v0.6.0 -m "Release 0.6.0"
git push origin v0.6.0
```

Monitor the workflow at <https://github.com/Sheng-Qi/oai-compatible-copilot/actions>. To remove and recreate a mistaken tag before a release is published:

```bash
git tag -d v0.6.0
git push origin :refs/tags/v0.6.0
```

## ✨ Features
- **Multi-API support**: OpenAI/Ollama/Anthropic/Gemini APIs (ModelScope, SiliconFlow, DeepSeek...)
- **Vision models**: Full support for image understanding capabilities
- **Advanced configuration**: Flexible chat request options with thinking/reasoning control
- **Multi-provider management**: Configure models from multiple providers simultaneously with automatic API key management
- **Multi-config per model**: Define different settings for the same model (e.g., GLM-4.6 with/without thinking)
- **Visual configuration UI**: Intuitive interface for managing providers and models
- **Auto-retry**: Handles API errors (429, 500, 502, 503, 504) with exponential backoff
- **Token usage**: Real-time token counting and provider API key management from status bar
- **Git integration**: Generate commit messages directly from source control
- **Import/export**: Easily share and backup configurations
- **Tools optimization**: Optimize agent `read_file` tool handling, avoid to read small chunks for large file.
- **Agents window support**: Configured models are published to the Agents window / Copilot harness through VS Code's built-in BYOK bridge (enabled by default); model list changes re-publish without a reload.

## Agents Window (New Copilot Mode)

The new Agents window defaults to `Session Target = Copilot`, which runs in the Agent Host process and does **not** call third-party `languageModelChatProviders` directly. It reuses them through the BYOK bridge instead — VS Code auto-flags non-`copilot` vendors as BYOK and `chat.agentHost.byokModels.enabled` defaults to on, so no per-model flag or setup command is needed:

1. In the Agents window / Chat view, keep `Session Target = Copilot` and pick your `custom-oaicopilot` model from the model picker. Alternatively switch `Session Target = Local` to call this extension directly as before.
2. If the models do not show up, check that `chat.agentHost.byokModels.enabled` has not been set to `false` and that `oaicopilot.models` is configured. Editing the model list re-publishes models without a window reload.
3. Cloud (remote coding agent / GitHub-hosted) sessions cannot use local keys — use local Agent Host or `Local` harness for third-party models.

### Remote SSH windows

VS Code 1.150 adds experimental support for sharing eligible **built-in BYOK provider groups** with remote Copilot Agent Hosts. Enable `chat.agentHost.byokModels.directEndpoints.enabled`, restart VS Code, and allow the host consent prompt when shown. The remote host calls eligible public HTTPS endpoints directly. Its TLS environment must trust the endpoint certificate.

This extension registers its own third-party provider through `vscode.lm.registerLanguageModelChatProvider` (`custom-oaicopilot`). VS Code 1.150's remote direct-endpoint support does **not** include third-party `vscode.lm` providers, so upgrading this extension alone does not make its models available in Remote-SSH Copilot harness sessions. The upstream limitation is tracked in [VS Code issue #348630](https://github.com/microsoft/vscode/issues/348630).

Remote direct endpoints currently exclude `localhost`, private-network hosts, HTTP endpoints, and hostnames ending in `.local`, `.internal`, or `.home.arpa`. Some Custom Endpoint options may also keep a model on the local bridge path. See the [VS Code 1.150 release notes](https://code.visualstudio.com/updates/v1_150#_use-your-own-model-keys-on-remote-agent-hosts) for the built-in provider scope and restrictions.

What works with this extension in a Remote-SSH window:

- **Regular Chat (Ask/Edit)** — the extension runs in the remote extension host and calls your endpoint from there. This is the supported path for remote work.
- Model enumeration, configuration UI, and status-bar token counting.

What remains unsupported:

- `Session Target = Copilot` (Agent Host / Copilot harness) sessions in a remote window cannot use models contributed by this extension. The experimental direct-endpoint setting does not change this provider boundary.

Workarounds:

1. In the remote window, use regular Chat instead of an Agent session.
2. Or open the same workspace in a **local** window (configure `oaicopilot.*` there) and run Agent sessions locally.

> If this extension's models disappear only after starting a Copilot session in a Remote-SSH window, the limitation is the missing remote bridge for third-party language-model providers, not this extension's model configuration. Built-in Custom Endpoint models that meet VS Code's direct-endpoint rules are a separate supported path in 1.150.

## Requirements
- VS Code 1.104.0 or higher.
- OpenAI-compatible provider API key.

## ⚡ Quick Start
1. Install this fork's VSIX from [GitHub Releases](https://github.com/Sheng-Qi/oai-compatible-copilot/releases), or use the upstream [Marketplace build](https://marketplace.visualstudio.com/items?itemName=johnny-zhao.oai-compatible-copilot) if you do not need the Agent replay fix.
2. Open VS Code Settings and configure `oaicopilot.baseUrl` and `oaicopilot.models`.
3. Open GitHub Copilot Chat interface.
4. Click the model picker and select "Manage Models...".
5. Choose "OAI Compatible" provider.
6. Enter your API key — it will be saved locally.
7. Select the models you want to add to the model picker.

### Settings Example

```json
"oaicopilot.baseUrl": "https://api-inference.modelscope.cn/v1",
"oaicopilot.models": [
    {
        "id": "Qwen/Qwen3-Coder-480B-A35B-Instruct",
        "owned_by": "modelscope",
        "context_length": 256000,
        "max_tokens": 8192,
        "temperature": 0,
        "top_p": 1
    }
]
```

## Proxy Configuration

Proxy settings support multiple proxies with environment-aware failover, so the same settings can work in both local windows and Remote-SSH windows:

- `oaicopilot.proxies`: named proxy profiles (`name` / `url` / `useIn`).
- `oaicopilot.proxy`: default proxy for models that do not define their own.
- `oaicopilot.models[].proxy`: per-model proxy.

A proxy value accepts:

1. a plain proxy URL: `http://127.0.0.1:2082` or `socks5h://127.0.0.1:1081`
2. a profile name from `oaicopilot.proxies`
3. a comma/space-separated failover list: `primary, fallback, direct` — candidates are TCP-probed in order and the first reachable one wins (probe timeout: `oaicopilot.proxyProbeTimeoutMs`, default 2000ms, `0` disables probing)
4. the keyword `direct` to force a direct connection

Resolution order:

1. `models[].proxy` (when set)
2. `oaicopilot.proxy`
3. auto: the first profile whose `useIn` matches the current environment
4. direct connection

An explicit invalid proxy spec, or one with no eligible candidates, fails rather than falling through. TCP probes select candidates before the request; they do not verify the proxy handshake or replay a failed inference request. With probing disabled, the first eligible candidate wins. HTTPS proxy servers and proxy URL credentials are not supported. Model discovery uses the default VS Code fetch path, not the model's proxy/timeout.

`useIn` filters by `vscode.env.remoteName`: `"local"` matches non-remote windows, `"remote"` matches any remote window, and other values prefix-match the remoteName (e.g. `"ssh"`, `"wsl"`). Omit it to allow the profile everywhere.

### SSH Remote Example

```json
"oaicopilot.proxies": [
    { "name": "local", "url": "http://127.0.0.1:2082", "useIn": ["local"] },
    { "name": "remote", "url": "socks5h://127.0.0.1:1081", "useIn": ["remote"] }
],
"oaicopilot.proxy": ""
```

With `useIn` tags, your local window automatically uses `http://127.0.0.1:2082` while the remote extension host uses `socks5h://127.0.0.1:1081` — no manual switching needed. Alternatively, keep `"oaicopilot.proxy": "local"` in user settings and set a different value for `oaicopilot.proxy` in the Remote-SSH `Remote [SSH: host]` settings tab; remote (machine) settings take precedence over user settings.

Notes:
- Keep the full `oaicopilot.proxies` list in user settings. Array settings do not merge across scopes, so put per-environment differences only in `oaicopilot.proxy`.
- Failover lists are probed per request (results cached for 60s); single candidates skip probing entirely and keep the previous fast path.
- Git commit message generation honors the same proxy resolution.
- Remote-SSH windows can use this extension for regular Chat, but Copilot/Agent Host sessions in a remote window cannot use BYOK models — see [Remote SSH windows (expected limitation)](#remote-ssh-windows-expected-limitation).

## ✨ Configuration UI

The extension provides a visual configuration interface that makes it easy to manage global settings, providers, and models without editing JSON files manually.

### Opening the Configuration UI

There are two ways to open the configuration interface:

1. **From the Command Palette**:
   - Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS)
   - Search for "OAICopilot: Open Configuration UI"
   - Select the command to open the configuration panel

2. **From the Status Bar**:
   - Click on the "OAICopilot" status bar item in the bottom-right corner of VS Code

<details>
<summary>Click Here for Details</summary>

### Workflow Example

1. **Add a Provider**:
   - Click "Add Provider" in the Provider Management section
   - Enter Provider ID: "modelscope"
   - Enter Base URL: "https://api-inference.modelscope.cn/v1"
   - Enter API Key: Your ModelScope API key
   - Select API Mode: "openai"
   - Click "Save"

2. **Add a Model**:
   - Click "Add Model" in the Model Management section
   - Select Provider: "modelscope"
   - Enter Model ID: "Qwen/Qwen3-Coder-480B-A35B-Instruct"
   - Configure basic parameters (context length, max tokens, etc.)
   - Click "Save Model"

3. **Use the Model in VS Code**:
   - Open GitHub Copilot Chat (`Ctrl+Shift+I` or `Cmd+Shift+I`)
   - Click the model picker in the chat input
   - Select "Manage Models..."
   - Choose "OAI Compatible" provider
   - Select your configured models
   - Start chatting with the model!

### Tips & Best Practices

- **Important**: If you use the configuration UI, the global baseURL and API key become invalid.
- **Provider IDs**: Use descriptive names that match the service (e.g., "modelscope", "iflow", "anthropic")
- **Model IDs**: Use the exact model identifier from the provider's documentation
- **Config IDs**: Use meaningful names like "thinking", "no-thinking", "fast", "accurate" for multiple configurations
- **Base URL Overrides**: Set model-specific base URLs when using models from different endpoints of the same provider
- **Save Frequently**: Changes are saved to VS Code settings immediately
- **Refresh**: Use the "Refresh" buttons to reload current configuration from VS Code settings

### Model family & System Prompts

VS Code Copilot has optimized system prompts for specific models. [Detailed introduction](https://github.com/microsoft/vscode-copilot-chat/blob/main/docs/prompts.md)

Below are the model family settings supported by Copilot:

| Model Family | General `family` | Specific Model `family` | Notes |
|---|---|---|---|
| Anthropic | 'claude', 'Anthropic'  | 'claude-sonnet-4-5', 'claude-haiku-4-5' |  |
| Gemini | 'gemini' | 'gemini-3-flash' | "github.copilot.chat.alternateGeminiModelFPrompt.enabled": true |
| xAI | 'grok-code' |  |  |
| OpenAI | 'gpt', 'o4-mini', 'o3-mini', 'OpenAI' | 'gpt-4.1', 'gpt-5-codex', 'gpt-5', 'gpt-5-mini', `!!family.startsWith('gpt-') && family.includes('-codex')`, `!!family.match(/^gpt-5\.\d+/i)` | "github.copilot.chat.alternateGptPrompt.enabled": true |

</details>

## ✨ Multi-API Mode

The extension supports five different API protocols to work with various model providers. You can specify which API mode to use for each model via the `apiMode` parameter.

### Supported API Modes

1. **`openai`** (default) - OpenAI Chat Completions API
   - Endpoint: `/chat/completions`
   - Header: `Authorization: Bearer <apiKey>`
   - Use for: Most OpenAI-compatible providers (ModelScope, SiliconFlow, etc.)

2. **`openai-responses`** - OpenAI Responses API
   - Endpoint: `/responses`
   - Header: `Authorization: Bearer <apiKey>`
   - Use for: OpenAI official Responses API (and compatible gateways like rsp4copilot)

3. **`ollama`** - Ollama native API
   - Endpoint: `/api/chat`
   - Header: `Authorization: Bearer <apiKey>` (or no header for local Ollama)
   - Use for: Local Ollama instances

4. **`anthropic`** - Anthropic Claude API
   - Endpoint: `/v1/messages`
   - Header: `x-api-key: <apiKey>`
   - Use for: Anthropic Claude models

5. **`gemini`** - Gemini native API
   - Endpoint: `/v1beta/models/{model}:streamGenerateContent?alt=sse`
   - Header: `x-goog-api-key: <apiKey>`
   - Use for: Google Gemini models (and compatible gateways like rsp4copilot)

<details>
<summary>Click Here for Details</summary>

### Configuration Examples
Mixed configuration with multiple API modes:

```json
"oaicopilot.models": [
    {
        "id": "GLM-4.6",
        "owned_by": "modelscope",
    },
    {
        "id": "llama3.2",
        "owned_by": "ollama",
        "baseUrl": "http://localhost:11434",
        "apiMode": "ollama"
    },
    {
        "id": "claude-3-5-sonnet-20241022",
        "owned_by": "anthropic",
        "baseUrl": "https://api.anthropic.com",
        "apiMode": "anthropic"
    }
]
```

### Important Notes
- The `apiMode` parameter defaults to `"openai"` if not specified.
- When using `ollama` mode, you can omit the API key (`ollama` by default) or set it to any string.
- Each API mode uses different message conversion logic internally to match provider-specific formats (tools, images, thinking).

</details>

## ✨ Multi-Provider Guide

> `owned_by` (alias: `provider` / `provide`) in model config is used for grouping provider-specific API keys. The storage key is `oaicopilot.apiKey.<providerIdLowercase>`.

1. Open VS Code Settings and configure `oaicopilot.models`.
2. Open command center ( Ctrl+Shift+P ), and search "OAICopilot: Set OAI Compatible Multi-Provider API Key" to configure provider-specific API keys.
3. Open GitHub Copilot Chat interface.
4. Click the model picker and select "Manage Models...".
5. Choose "OAI Compatible" provider.
6. Select the models you want to add to the model picker.

<details>
<summary>Click Here for Details</summary>

### Settings Example

```json
"oaicopilot.baseUrl": "https://api-inference.modelscope.cn/v1",
"oaicopilot.models": [
    {
        "id": "Qwen/Qwen3-Coder-480B-A35B-Instruct",
        "owned_by": "modelscope",
        "context_length": 256000,
        "max_tokens": 8192,
        "temperature": 0,
        "top_p": 1
    },
    {
        "id": "qwen3-coder",
        "owned_by": "iflow",
        "baseUrl": "https://apis.iflow.cn/v1",
        "context_length": 256000,
        "max_tokens": 8192,
        "temperature": 0,
        "top_p": 1
    }
]
```

</details>

## ✨ Multi-config for the same model

You can define multiple configurations for the same model ID by using the `configId` field. This allows you to have the same base model with different settings for different use cases.

<details>
<summary>Click Here for Details</summary>

To use this feature:

1. Add the `configId` field to your model configuration
2. Each configuration with the same `id` must have a unique `configId`
3. The model will appear as separate entries in the VS Code model picker

### Settings Example

```json
"oaicopilot.models": [
    {
        "id": "glm-4.6",
        "configId": "thinking",
        "owned_by": "zai",
        "temperature": 0.7,
        "top_p": 1,
        "thinking": {
            "type": "enabled"
        }
    },
    {
        "id": "glm-4.6",
        "configId": "no-thinking",
        "owned_by": "zai",
        "temperature": 0,
        "top_p": 1,
        "thinking": {
            "type": "disabled"
        }
    }
]
```

In this example, you'll have three different configurations of the glm-4.6 model available in VS Code:
- `glm-4.6::thinking` - use GLM-4.6 with thinking
- `glm-4.6::no-thinking` - use GLM-4.6 without thinking

</details>

### Shared Responses prompt-cache keys

To reuse the generated `prompt_cache_key` when switching providers in the same conversation, set the same `"responsesCacheGroup": "my-sol-providers"` on both `openai-responses` model entries with the same base `id`. Keep their `configId` values distinct. Leave the group unset for the default per-configuration isolation.

This does not override an explicit `extra.prompt_cache_key` or apply to `opencodeSession`. It does not guarantee upstream cache hits or make encrypted reasoning portable across providers.

## ✨ Custom Headers

You can specify custom HTTP headers that will be sent with every request to a specific model's provider. This is useful for:

- API versioning headers
- Custom authentication headers (in addition to the standard Authorization header)
- Provider-specific headers required by certain APIs
- Request tracking or debugging headers

<details>
<summary>Click Here for Details</summary>

### Custom Headers Example

```json
"oaicopilot.models": [
    {
        "id": "custom-model",
        "owned_by": "provider",
        "baseUrl": "https://api.example.com/v1",
        "headers": {
            "X-API-Version": "2024-01",
            "X-Request-Source": "vscode-copilot",
            "Custom-Auth-Token": "additional-token-if-needed"
        }
    }
]
```

**Important Notes:**
- Custom headers are merged with default headers (Authorization, Content-Type, User-Agent)
- If a custom header conflicts with a default header, the custom header takes precedence
- Headers are applied on a per-model basis, allowing different headers for different providers
- Header values must be strings

</details>

## ✨ Custom Request body parameters

The `extra` field allows you to add arbitrary parameters to the API request body. This is useful for provider-specific features that aren't covered by the standard parameters.

### How it works
- Parameters in `extra` are merged directly into the request body
- Works with all API modes (`openai`, `openai-responses`, `ollama`, `anthropic`, `gemini`)
- Values can be any valid JSON type (string, number, boolean, object, array)

<details>
<summary>Click Here for Details</summary>

### Common use cases
- **OpenAI-specific parameters**: `seed`, `logprobs`, `top_logprobs`, `suffix`, `presence_penalty` (if not using standard parameter)
- **Provider-specific features**: Custom sampling methods, debugging flags
- **Experimental parameters**: Beta features from API providers

### Configuration Example

```json
"oaicopilot.models": [
    {
        "id": "custom-model",
        "owned_by": "openai",
        "extra": {
            "seed": 42,
            "logprobs": true,
            "top_logprobs": 5,
            "suffix": "###",
            "presence_penalty": 0.1
        }
    },
    {
        "id": "local-model",
        "owned_by": "ollama",
        "baseUrl": "http://localhost:11434",
        "apiMode": "ollama",
        "extra": {
            "keep_alive": "5m",
            "raw": true
        }
    },
    {
        "id": "claude-model",
        "owned_by": "anthropic",
        "baseUrl": "https://api.anthropic.com",
        "apiMode": "anthropic",
        "extra": {
            "service_tier": "standard_only"
        }
    }
]
```

### Show thinking in Copilot
These are provider-specific parameters that can make Copilot show a **Thinking** block (if the provider/model supports it).

#### OpenAI Responses
Use `apiMode: "openai-responses"` and set the reasoning summary mode:

```json
{
  "id": "gpt-4o-mini",
  "owned_by": "openai",
  "baseUrl": "https://api.openai.com/v1",
  "apiMode": "openai-responses",
  "reasoning_effort": "high",
  "extra": {
    "reasoning": {
      "summary": "detailed"
    }
  }
}
```

#### Gemini
Use `apiMode: "gemini"` and enable thought summaries:

```json
{
  "id": "gemini-3-flash-preview",
  "owned_by": "gemini",
  "baseUrl": "https://generativelanguage.googleapis.com",
  "apiMode": "gemini",
  "extra": {
    "generationConfig": {
      "thinkingConfig": {
        "includeThoughts": true
      }
    }
  }
}
```

### Important Notes
- Parameters in `extra` are added after standard parameters
- If an `extra` parameter conflicts with a standard parameter, the `extra` value takes precedence
- Use this for provider-specific features only
- Standard parameters (temperature, top_p, etc.) should use their dedicated fields when possible
- API provider must support the parameters you specify

</details>

## Model Parameters
All parameters support individual configuration for different models, providing highly flexible model tuning capabilities.

- `id` (required): Model identifier
- `owned_by` (required): Model provider
- `displayName`: Display name for the model that will be shown in the Copilot interface.
- `configId`: Configuration ID for this model. Allows defining the same model with different settings (e.g. 'glm-4.6::thinking', 'glm-4.6::no-thinking')
- `family`: Model family (e.g., 'gpt-4', 'claude-3', 'gemini'). Enables model-specific optimizations and behaviors. Defaults to 'oai-compatible' if not specified.
- `baseUrl`: Model-specific base URL. If not provided, the global `oaicopilot.baseUrl` will be used
- `context_length`: The context length supported by the model. Default value is 128000
- `max_tokens`: Maximum number of tokens to generate (range: [1, context_length]). Default value is 4096
- `max_completion_tokens`: Maximum number of tokens to generate (OpenAI new standard parameter)
- `vision`: Whether the model supports vision capabilities. Defaults to false
- `temperature`: Sampling temperature (range: [0, 2]). Controls the randomness of the model's output:
  - **Lower values (0.0-0.3)**: More focused, consistent, and deterministic. Ideal for precise code generation, debugging, and tasks requiring accuracy.
  - **Moderate values (0.4-0.7)**: Balanced creativity and structure. Good for architecture design and brainstorming.
  - **Higher values (0.7-2.0)**: More creative and varied responses. Suitable for open-ended questions and explanations.
  - **Best Practice**: Set to `0` to align with GitHub Copilot's default deterministic behavior for consistent code suggestions. Thinking-enabled models suggest `1.0` to ensure optimal performance of the thinking mechanism.
- `top_p`: Top-p sampling value (range: (0, 1]). Optional parameter
- `top_k`: Top-k sampling value (range: [1, ∞)). Optional parameter
- `min_p`: Minimum probability threshold (range: [0, 1]). Optional parameter
- `frequency_penalty`: Frequency penalty (range: [-2, 2]). Optional parameter
- `presence_penalty`: Presence penalty (range: [-2, 2]). Optional parameter
- `repetition_penalty`: Repetition penalty (range: (0, 2]). Optional parameter
- `enable_thinking`: Enable model thinking and reasoning content display (for non-OpenRouter providers)
- `thinking_budget`: Maximum token count for thinking chain output. Optional parameter
- `reasoning`: OpenRouter reasoning configuration, includes the following options:
  - `enabled`: Enable reasoning functionality (if not specified, will be inferred from effort or max_tokens)
  - `effort`: Reasoning effort level (high, medium, low, minimal, auto)
  - `exclude`: Exclude reasoning tokens from the final response
  - `max_tokens`: Specific token limit for reasoning (Anthropic style, as an alternative to effort)
- `thinking`: Thinking configuration for Zai provider
  - `type`: Set to 'enabled' to enable thinking, 'disabled' to disable thinking
- `reasoning_effort`: Reasoning effort level (OpenAI reasoning configuration)
- `service_tier`: Deprecated since 0.5.0 and ignored. The tier is now global — see `oaicopilot.serviceTier` below. (Unrelated: Anthropic's own `service_tier: standard_only` can still be sent via `extra`.)
- `headers`: Custom HTTP headers to be sent with every request to this model's provider (e.g., `{"X-API-Version": "v1", "X-Custom-Header": "value"}`). These headers will be merged with the default headers (Authorization, Content-Type, User-Agent)
- `proxy`: Optional per-model proxy: a proxy URL, a profile name from `oaicopilot.proxies`, a comma/space-separated failover list (`'primary, fallback, direct'`), or the keyword `direct`. Empty falls back to the global `oaicopilot.proxy` setting.
- `extra`: Extra request body parameters.
- `include_reasoning_in_request`: Whether to include reasoning_content in assistant messages sent to the API. Supports deepseek-v3.2 and similar models.
- `apiMode`: API mode: 'openai' (Default) for API (/chat/completions), 'openai-responses' for API (/responses), 'ollama' for API (/api/chat), 'anthropic' for API (/v1/messages), 'gemini' for API (/v1beta/models/{model}:streamGenerateContent?alt=sse).
- `delay`: Model-specific delay in milliseconds between consecutive requests. If not specified, falls back to global `oaicopilot.delay` configuration.
- `useForCommitGeneration`: Whether to be used for Git commit message generation. Not supports gemini apiMode.

## Global Settings

- `oaicopilot.serviceTier`: Global preference (`default` / `fast`). Add `"useGlobalServiceTier": true` to each GPT-6+ model whose endpoint supports `service_tier`. Standard omits the field; `extra.service_tier` remains an explicit override.
- Responses does not request encrypted reasoning by default outside `opencodeSession`. Add `"extra": { "include": ["reasoning.encrypted_content"] }` if your endpoint supports it and you need it. Stream failures are reported without a compatibility resend. Text-derived cache affinity is best effort, not a unique conversation ID.

## Thanks to

Thanks to all the people who contribute.

- [Contributors](https://github.com/JohnnyZ93/oai-compatible-copilot/graphs/contributors)
- [Hugging Face Chat Extension](https://github.com/huggingface/huggingface-vscode-chat)
- [VS Code Chat Provider API](https://code.visualstudio.com/api/extension-guides/ai/language-model-chat-provider)

## Support & License
- Open issues: https://github.com/JohnnyZ93/oai-compatible-copilot/issues
- License: MIT License Copyright (c) 2025 Johnny Zhao
