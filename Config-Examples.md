# OpenAI-native

```toml
provider = "openai-native"
endpoint = "https://api.openai.com/v1/responses"
api_key = "YOUR_API_KEY"
model = "gpt-6-astra"
```

# OpenAI-compatible

```toml
provider = "openai-compatible"
endpoint = "https://your-provider.com/v1/chat/completions"
api_key = "YOUR_API_KEY"
model = "your-model"
```

# LLama

```toml
provider = "llama"
endpoint = "http://localhost:8080/v1/chat/completions"
model = "your-model"
```

# Ollama

```toml
provider = "ollama"
endpoint = "http://localhost:11434/v1/chat/completions"
model = "your-model"
```