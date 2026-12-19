A local model can only read as many tokens as its context window holds. With Ollama that window is set on the Ollama side, not by Glint, and on most home hardware the default is smaller than a full-size Glint prompt. If the prompt doesn't fit, the summary is written from part of the diff, or comes back empty.

This page explains how the two limits relate and how to set them.

---

## Two limits, set in two places

| Limit | Set where | What it controls |
| :--- | :--- | :--- |
| `MAX_DIFF_CHARS` | Glint's `.env` | How many characters of diff Glint puts in the prompt (default `20000`). See [Configuration](Configuration#diff-size). |
| Context length | Ollama | How many tokens the model can hold: the whole prompt **plus** the reply it writes. |

Glint talks to Ollama through the OpenAI-compatible API, and that API has no field for the context size. Ollama's own documentation says so, and points to a Modelfile instead. So Glint can't raise the window for you; you set it in Ollama, and set `MAX_DIFF_CHARS` to fit inside it.

## Ollama's default

Ollama picks a default context length from the GPU memory available:

| VRAM | Default context |
| :--- | :--- |
| Under 24 GiB | 4k tokens |
| 24 to 48 GiB | 32k tokens |
| 48 GiB or more | 256k tokens |

Check what a loaded model actually got with `ollama ps`; the `CONTEXT` column shows it.

## How much a Glint prompt needs

As a rough guide, code runs about 4 characters per token. A full 20,000-character diff is about 5,000 tokens. Add the merge request title, description and instructions, and leave room for a reply of up to about 1,000 tokens.

| `MAX_DIFF_CHARS` | Approximate diff tokens | Context length to set |
| :--- | :--- | :--- |
| `8000` | 2,000 | 4k (the default under 24 GiB VRAM) |
| `20000` (default) | 5,000 | 8k or more |
| `40000` | 10,000 | 16k or more |

These are estimates. Dense or minified code uses more tokens per character, so leave headroom.

## Setting the context length

Larger contexts use more memory. Check that the model still fits on the GPU afterwards: `ollama ps` shows `100% GPU` in the `PROCESSOR` column when it does.

**For the whole server**, set `OLLAMA_CONTEXT_LENGTH` where Ollama starts:

```bash
OLLAMA_CONTEXT_LENGTH=8192 ollama serve
```

For a systemd install, add `Environment="OLLAMA_CONTEXT_LENGTH=8192"` with `systemctl edit ollama`, then restart it. For the Ollama container, pass `-e OLLAMA_CONTEXT_LENGTH=8192`. The desktop app has a context length slider in its settings.

**For one model**, create a variant with a Modelfile and point Glint at it:

```text
FROM llama3.2
PARAMETER num_ctx 8192
```

```bash
ollama create llama3.2-8k -f Modelfile
```

```dotenv
OPENAI_MODEL=llama3.2-8k
```

The per-model approach is useful when several projects or Glint instances share one Ollama server and only some of them need the larger window.

## If you can't raise it

Lower `MAX_DIFF_CHARS` to fit the window you have. The Ollama example in [Configuration](Configuration#ai-providers) uses `8000` for this reason, which fits the 4k default. Large merge requests are then summarized from the first part of their diff, and the prompt tells the model the diff was cut; [issue #58](https://github.com/Chuckworks-Engineering/Glint/issues/58) tracks choosing which files to keep and listing the ones left out.

## Signs the context is too small

- The summary describes only the first few files of a larger merge request.
- `Unexpected response structure from the OpenAI-compatible API` in the log (see [Troubleshooting](Troubleshooting)).
- Summaries come back empty or cut off, even though the same merge request works with a hosted model.

Other OpenAI-compatible servers, such as LM Studio and vLLM, also set the context size on the server side. Check their documentation for the equivalent setting.

---

Source: Ollama documentation, [Context length](https://docs.ollama.com/context-length) and [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility) (checked December 2026).
