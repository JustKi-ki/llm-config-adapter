---
name: llm-config-adapter
description: Audit and adapt LLM model configuration in a code project. Use when the user asks to analyze model/API/provider configuration, determine whether a project is OpenAI-only, OpenAI-compatible, framework-provider-specific, multi-provider, or hardcoded to certain models, migrate between OpenAI, DeepSeek, Qwen, Kimi, Zhipu, OpenRouter, Azure, local vLLM/Ollama-compatible endpoints, or decide whether framework-specific model capability metadata such as AutoGen model_info is needed before changing configuration.
---

# LLM Config Adapter

## Goal

Assess how a project connects to LLMs, identify its current model compatibility, and guide the user through a three-round decision process before changing code or configuration.

Keep three layers separate:

- Connection: API key, base URL, model name, provider id, API surface.
- Framework behavior: wrappers, provider registries, client factories, local model validation, tool/JSON/structured-output handling.
- Model capability metadata: framework-specific declarations such as AutoGen `model_info`, LiteLLM custom model entries, or LlamaIndex metadata.

## Three-Round Workflow

Use this strict interaction model unless the user explicitly asks for a one-shot implementation.

### Round 1: Diagnose and ask

Inspect the project, then output only:

1. Current model compatibility classification.
2. One short explanation of why.
3. Relevant target compatibility choices.
4. One concise question asking which target the user wants.

Do not output detailed code changes, long file evidence, full risk analysis, or implementation steps in Round 1. Mention secret exposure only as a short warning if real keys are visible.

### Round 2: Propose and ask

After the user chooses a target compatibility, explain:

1. Files that need changes.
2. Specific code/config changes to make.
3. Whether framework-specific capability metadata is needed, such as AutoGen `model_info`, and why.
4. Any optional cleanup, such as `.env.example` creation or secret-history cleanup.
5. One concise question asking whether to apply the changes.

Do not edit files in Round 2 unless the user has already explicitly asked to implement without another confirmation.

### Round 3: Modify and verify

Only after the user approves the Round 2 plan:

1. Edit the files narrowly.
2. Run local verification such as syntax checks or import-only initialization.
3. Report changed files, new configuration contract, verification result, and remaining user actions.

Avoid live model/API calls unless the user explicitly requests them.

## Inspection Workflow

1. Inspect the project before proposing edits.
   - Read dependency files: `requirements.txt`, `pyproject.toml`, `package.json`, lockfiles, Docker files.
   - Read config files: `.env`, `.env.example`, `.env.template`, `config.*`, `settings.*`, `.codex/config.toml`.
   - Search code for LLM clients and model strings: `OpenAI`, `AsyncOpenAI`, `OpenAIChatCompletionClient`, `ChatOpenAI`, `litellm`, `completion(`, `LlamaIndex`, `AzureOpenAI`, `base_url`, `api_key`, `model`.
   - Treat real API keys as secrets. Do not repeat full keys in the response.

2. Classify the current compatibility.
   - `OpenAI-only`: uses official OpenAI defaults or OpenAI-only model assumptions.
   - `OpenAI-compatible`: exposes `base_url`, `api_key`, and `model` without provider-specific branching.
   - `framework-provider-specific`: uses a framework's provider class or registry, such as Azure, Anthropic, Bedrock, or Ollama wrappers.
   - `multi-provider`: has provider selection, routing, fallback, or per-provider configs.
   - `hardcoded-model`: model, base URL, or provider is embedded in code instead of config.
   - `unclear/mixed`: multiple conflicting paths exist.

3. Explain fit and risk briefly when Round 2 or a full report is requested.
   - Name the framework and files involved.
   - Say whether the current setup can use OpenAI-compatible providers such as DeepSeek/Qwen/Kimi/OpenRouter/local vLLM.
   - Identify risks: hardcoded values, provider-specific parameters, missing base URL, unknown model capability metadata, secret leakage, deprecated API surface, unsupported tool/JSON/structured-output parameters.

4. Ask before changing compatibility strategy.
   - Offer only relevant options:
     - OpenAI official only.
     - OpenAI-compatible generic.
     - Multi-provider switchable.
     - Framework-native provider setup.
   - Ask for the target provider/model only when local files do not make it clear.
   - Do not edit yet if the user's target is ambiguous.

5. Decide whether capability metadata is needed.
   - Capability metadata is needed when the framework performs local model capability checks and the model is not one of its built-in known models.
   - Do not call these fields "OpenAI standard" unless they are official OpenAI API fields.
   - For AutoGen, non-built-in OpenAI-compatible models often need `model_info`.
   - For other frameworks, read `references/framework-capabilities.md` only when needed.

6. Implement narrowly only in Round 3 after the user confirms.
   - Prefer `.env.example` or placeholder `.env` values; never introduce real keys.
   - Keep connection variables generic unless the user asks for provider-specific names.
   - Use framework-scoped names for framework-only metadata, for example `AUTOGEN_MODEL_FUNCTION_CALLING` instead of `OPENAI_MODEL_FUNCTION_CALLING`.
   - Preserve existing behavior unless changing compatibility requires otherwise.

7. Verify locally.
   - Run syntax checks or import-only initialization where possible.
   - Avoid live API calls unless the user explicitly asks and credentials/network use are appropriate.
   - Report whether verification reached only local initialization or a real model request.

## Output Shape

### Round 1 Template

```text
当前模型适配性：<classification>
判断：<one short reason>

你想改成哪种适配性？
1. 保持当前
2. OpenAI 官方专用
3. OpenAI-compatible 通用
4. 多供应商可切换
5. 框架原生最佳实践
```

Only include choices that make sense for the project. If secrets are visible, add one short line: `注意：发现真实 API key，后续建议轮换或清理。`

### Round 2 Template

```text
按你的目标，需要这样改：
- <file>: <specific change>
- <file>: <specific change>

能力声明：<needed/not needed; framework-specific reason>
可选清理：<optional items>

是否按这个方案修改？
```

### Round 3 Template

```text
已修改：
- <file>

新配置约定：<short contract>
验证：<commands/results>
剩余动作：<fill key/model/etc.>
```

## Safety Rules

- Mask API keys and tokens. Show only prefixes such as `sk-...` if necessary.
- Warn when secrets appear in committed files, history folders, logs, or screenshots.
- Do not delete secret history, rotate keys, or rewrite history unless the user explicitly asks.
- Do not claim a model/provider works without either documentation evidence or a successful live call.
- Distinguish "OpenAI-compatible API" from "OpenAI-hosted model".

## References

- Read `references/framework-capabilities.md` when deciding framework-specific capability metadata.
