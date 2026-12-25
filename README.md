# J-IDE's recommended local models

J-IDE reads `local_models.json` once a day and suggests a model from it when that model suits
your computer and would be better than the ones you have. Nothing is downloaded until you click Install.

A model is added only when it's in [Ollama's library](https://ollama.com/library) and it has done
a real job for us in J-IDE.

## Adding a model

Add an entry to `models`:

```json
{"provider": "ollama", "model": "name:size", "tier": "local",
 "context_window": 131072, "max_output": 8192, "reasoning": "none", "supports_tools": true,
 "why": "One sentence: the real job it did.",
 "local": {"name": "Name 20B", "label": "Name 20B: what it's for", "family": "name",
           "params_b": 20, "quant": "Q4_K_M", "download_gb": 12, "vram_gb": 13,
           "use_cases": ["coding", "agentic"]}}
```

For a mixture-of-experts model, add `active_params_b` to `local`. `use_cases` can be any of
`general`, `coding`, `agentic`, `reasoning`, `writing` and `fast`, best first.
J-IDE leaves out an entry with a name that isn't in Ollama's own library form, or sizes that make no sense.
