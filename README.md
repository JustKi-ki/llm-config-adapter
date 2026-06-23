# LLM Config Adapter

Audit and adapt LLM model configuration in code projects.

This skill helps Codex inspect how a project connects to LLMs, classify the current model compatibility, and guide the user through a staged decision process before changing code or configuration.

## What It Does

- Detects common LLM frameworks and clients, including AutoGen, OpenAI SDK, LangChain, LiteLLM, LlamaIndex, CrewAI, and Semantic Kernel.
- Classifies the current setup as OpenAI-only, OpenAI-compatible, framework-provider-specific, multi-provider, hardcoded-model, or mixed.
- Identifies whether framework-specific capability metadata is needed, such as AutoGen `model_info`.
- Separates connection settings from framework behavior and model capability declarations.
- Protects secrets by masking API keys and warning about visible key material.
- Uses a three-round workflow: diagnose, propose, then modify only after confirmation.

## Workflow

1. Round 1: report only the current model compatibility and ask what target compatibility the user wants.
2. Round 2: after the user chooses, explain the exact files and configuration changes needed, then ask whether to apply them.
3. Round 3: after approval, make the changes and run local verification.

## Typical Use

Ask Codex:

```text
Use llm-config-adapter to analyze this project's model configuration.
```

Or:

```text
Analyze whether this project can use DeepSeek or another OpenAI-compatible model.
```

## Files

- `SKILL.md`: main skill instructions.
- `agents/openai.yaml`: Codex UI metadata.
- `references/framework-capabilities.md`: framework-specific notes for capability metadata.

## Notes

This skill does not claim a provider or model works unless there is documentation evidence or a successful live call. It distinguishes OpenAI-compatible APIs from OpenAI-hosted models.
