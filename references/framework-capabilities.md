# Framework Capability Metadata

Use this reference only after identifying the framework in the project.

## AutoGen

Common client: `autogen_ext.models.openai.OpenAIChatCompletionClient`.

For non-built-in model names, AutoGen may require `model_info` so it can decide how to use the model.

Typical fields:

```python
model_info = {
    "vision": False,
    "function_calling": True,
    "json_output": True,
    "structured_output": True,
    "family": "unknown",
}
```

Use framework-scoped env names for these values, for example:

```env
AUTOGEN_MODEL_FAMILY="unknown"
AUTOGEN_MODEL_VISION=false
AUTOGEN_MODEL_FUNCTION_CALLING=true
AUTOGEN_MODEL_JSON_OUTPUT=true
AUTOGEN_MODEL_STRUCTURED_OUTPUT=true
```

Set values according to the target model and endpoint. Do not assume all OpenAI-compatible models support tools or structured output.

## OpenAI Python SDK

Common clients: `OpenAI`, `AsyncOpenAI`, `AzureOpenAI`.

The SDK does not require local `model_info`. It sends requests to the configured endpoint. Unsupported model names or parameters fail at request time.

Generic OpenAI-compatible config is usually:

```python
client = OpenAI(api_key=api_key, base_url=base_url)
response = client.chat.completions.create(model=model, messages=messages)
```

## LangChain

Common wrappers: `ChatOpenAI`, `AzureChatOpenAI`, provider-specific chat model classes.

LangChain usually does not use a single `model_info` object. Capabilities are expressed through wrapper choice and methods such as tool binding or structured output helpers.

Check whether the project uses:

- `ChatOpenAI(base_url=..., api_key=..., model=...)` for OpenAI-compatible use.
- Provider-specific wrappers for native integrations.
- `bind_tools`, `with_structured_output`, `response_format`, or `model_kwargs`.

## LiteLLM

Common calls: `litellm.completion`, `acompletion`, proxy configuration.

LiteLLM usually relies on provider/model naming and routing. For custom endpoints, inspect whether the project uses:

- `api_base` or `base_url`.
- `custom_llm_provider`.
- model aliases in LiteLLM config.
- proxy config with model lists.

Capability and pricing metadata may live in a LiteLLM model registry or proxy config rather than code.

## LlamaIndex

Common wrappers: OpenAI-compatible LLM wrappers, provider-specific LLM classes.

Capability metadata may appear as wrapper metadata, context-window settings, chat-model flags, function-calling flags, or structured prediction support.

Check for:

- `context_window`
- `num_output`
- `is_chat_model`
- `is_function_calling_model`
- structured prediction or tool-calling helpers

## CrewAI and Semantic Kernel

These often delegate model behavior to an underlying provider wrapper or SDK client.

Inspect the underlying configured client first, then classify compatibility from that layer.
