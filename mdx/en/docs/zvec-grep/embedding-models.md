# Embedding Models (/en/docs/zvec-grep/embedding-models)



The embedding model affects language coverage, memory use, input length, indexing speed, and semantic quality.

## Recommended Starting Point [#recommended-starting-point]

Start with the built-in default:

```bash
zg --index
```

Zvec-Grep uses `local/potion-code-16m-v2` when no model is configured. Change it only when the workspace needs different language coverage, input length, or retrieval quality.

## Configure Local Models [#configure-local-models]

### Defaults and overrides [#defaults-and-overrides]

For a new index, `--embedding` takes priority over `ZVEC_GREP_EMBEDDING`, then the configured global default. These are independent options:

```bash
# Select the model stored in this workspace's index
zg --index --embedding local/potion-multilingual-128m

# Set the default for future indexes
zg --config model set local/potion-multilingual-128m --default

# Override the default for this process
ZVEC_GREP_EMBEDDING=local/potion-retrieval-32m zg --index
```

### Supported local models [#supported-local-models]

| Model                                | Best for                               | Runtime        |
| ------------------------------------ | -------------------------------------- | -------------- |
| `local/potion-code-16m-v2`           | Fast first index for code              | Model2Vec FP16 |
| `local/potion-retrieval-32m`         | English documents                      | Model2Vec FP32 |
| `local/potion-multilingual-128m`     | Multilingual documents                 | Model2Vec FP32 |
| `local/all-minilm-l6-v2`             | Short English text                     | ONNX Q4        |
| `local/bge-small-en-v1.5`            | English passages                       | ONNX Q4        |
| `local/multilingual-e5-small`        | Compact multilingual retrieval         | ONNX Q8        |
| `local/jina-embeddings-v2-base-code` | Long-context multilingual code         | ONNX Q8        |
| `local/gte-modernbert-base`          | Long English documents                 | ONNX Q4        |
| `local/nomic-embed-text-v1.5`        | Long English documents and queries     | ONNX Q4        |
| `local/embeddinggemma-300m`          | Multilingual code and documents        | GGUF Q8\_0     |
| `local/qwen3-embedding-0.6b`         | Higher-capacity multilingual retrieval | GGUF Q8\_0     |

### Device and cache [#device-and-cache]

Device support depends on the model backend, platform, and installed runtime:

* Potion models run on CPU.
* GGUF models support CPU, Metal on macOS, and CUDA on supported Linux/Windows x64 installations.
* ONNX models use CPU on macOS, including when `metal` is requested. CUDA requires the matching runtime on Linux/Windows x64; compatible Windows runtimes can also use DirectML.
* Vulkan requires a custom build/runtime and is not included in the published packages.

```bash
zg --index --embedding local/jina-embeddings-v2-base-code --device auto
zg --config model set local/jina-embeddings-v2-base-code --device cpu
```

Use `ZVEC_GREP_DEVICE` for a process-level override. Models are cached in `~/.zvec-grep/models` by default; change it with `--model-cache` or `ZVEC_GREP_MODEL_CACHE`.

Explicit `--device` and `--model-cache` options on `zg --index` are saved for the workspace. The same options on a search apply only to that query and its refresh.

### Change a local model [#change-a-local-model]

Existing indexes keep their stored model. Rebuild to change it; changing only the device does not require a rebuild.

```bash
zg --index --rebuild --embedding local/potion-multilingual-128m
```

## Configure Remote Models [#configure-remote-models]

Remote models avoid local inference but send authorized workspace content and queries to the configured provider.

### Supported remote models [#supported-remote-models]

| Model                         | Best for                                       |
| ----------------------------- | ---------------------------------------------- |
| `qwen/text-embedding-v4`      | Managed text retrieval                         |
| `qwen/qwen3.7-text-embedding` | Very long text inputs                          |
| `qwen/qwen3-vl-embedding`     | Text retrieval through the multimodal endpoint |

Zvec-Grep currently indexes text only, including when the selected model also supports images.

### Configure the provider [#configure-the-provider]

```bash
zg --config provider set qwen --api-key "$DASHSCOPE_API_KEY"
zg --config model set qwen/text-embedding-v4 --default
```

### Authorize remote access [#authorize-remote-access]

Provider credentials enable access but do not authorize data transfer. Use `--allow-remote` once, or grant access for the current workspace:

```bash
zg --index --embedding qwen/text-embedding-v4 --allow-remote

zg --auth grant --capability embedding --scope workspace
```

Use `zg --auth status` to inspect grants and `zg --auth revoke` to remove them.

### Change remote configuration [#change-remote-configuration]

Changing the model or endpoint requires a rebuild. Changing only the API key does not.

## Configure a custom HTTP model [#configure-a-custom-http-model]

A service that implements the [OpenAI text embeddings contract](https://developers.openai.com/api/reference/resources/embeddings/methods/create) can be configured without adding a compiled model entry. Use an alias beginning with `http/`; the alias identifies the model in zg, while `model` is the model ID sent to the service.

Merge the following entry into `~/.zvec-grep/config.json` (on Windows, `%USERPROFILE%\.zvec-grep\config.json`). Set the dimension and input limit to the values supported by your model:

```json
{
  "version": 1,
  "models": {
    "http/my-embedding": {
      "endpoint": "http://127.0.0.1:8080/v1",
      "model": "my-served-model",
      "dimension": 768,
      "maxInputTokens": 2048,
      "auth": "none"
    }
  }
}
```

Index the current workspace with this model:

```bash
zg --index --embedding http/my-embedding --allow-remote
```

Optionally, make it the global default for future indexes. This does not change existing indexes:

```bash
zg --config model set http/my-embedding --default
```

HTTP services require content-transfer authorization even on localhost. For a remembered workspace grant, use `zg --auth grant --capability embedding --scope workspace`. The grant covers all remote embedding models and endpoints for the workspace. The same model reference is available to MCP index setup and indexing.

### Endpoint and authentication [#endpoint-and-authentication]

An endpoint ending in `/v1` or `/v1/` resolves to `/v1/embeddings`. A full endpoint such as `https://embeddings.example.com/custom/encode` is used as specified. Only HTTP(S) URLs without user information, query parameters, or fragments are accepted. Redirects are not followed, so requests remain at the authorized destination.

`auth` is required. With `"auth": "none"`, zg sends no `Authorization` header, ignores `--api-key` and other providers' keys, and stores no credentials.

For Bearer authentication, set `"auth": "bearer"` and optionally configure an environment variable fallback with `apiKeyEnv`:

```json
"auth": "bearer",
"apiKeyEnv": "EMBEDDING_API_KEY"
```

Bearer HTTP models honor `--api-key` for both indexing and queries, including when the CLI forwards requests to a resident daemon. Credential precedence is:

1. Explicit `--api-key` passed for the current command
2. Encrypted API key saved in the workspace
3. Environment variable named by `apiKeyEnv` (read from the process running zg, or from the daemon's own environment in server mode)

Credential persistence matches Qwen: `--api-key` supplied during `zg --index` is saved encrypted in the workspace (`.zvec-grep/manifest.json` with `.zvec-grep/credentials.key`), while `--api-key` supplied on a query is temporary for that run and is not saved. When authenticating through `apiKeyEnv`, the secret is not saved. Because `http/` models do not belong to a built-in provider, `providers.<provider>.apiKey` and generic environment variables such as `ZVEC_GREP_API_KEY` do not apply. Do not put keys in the endpoint URL.

Services behind a gateway may need extra request headers, for example for routing, attribution, or an access service token. Add them with `headers`:

```json
"headers": { "X-Gateway-Route": "embeddings" }
```

zg sends these headers with indexing and query requests to the endpoint currently configured for the model. An index saved with a different endpoint, or a different `--endpoint` on the command line, does not receive them. In server mode the daemon reads them from its own global configuration. Configure `Authorization` with `auth` and `apiKeyEnv` instead. Headers set by zg or its HTTP client (`Authorization`, `Content-Type`, `Content-Length`, `Host`, `Connection`, `Transfer-Encoding`, `traceparent`, `tracestate`, and `baggage`) are rejected, as are names repeated with different capitalization. Header values are not saved with the index and are not included in error messages.

### Limits and request format [#limits-and-request-format]

The request contains `model` and `input`. Responses must contain one indexed `data[].embedding` numeric vector per input. zg restores input order and rejects missing or duplicate indices, invalid dimensions, and non-finite values.

| Field                            | Default  | Meaning                                                                                                                         |
| -------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `endpoint`                       | Required | HTTP(S) URL without user info, query parameters, or fragments.                                                                  |
| `model`                          | Required | Model ID sent to the service.                                                                                                   |
| `dimension`                      | Required | Expected vector length, greater than zero.                                                                                      |
| `maxInputTokens`                 | Required | Input budget used for chunking; choose a limit suitable for the service's tokenizer.                                            |
| `auth`                           | Required | `none` or `bearer`.                                                                                                             |
| `apiKeyEnv`                      | None     | Optional fallback environment variable for `bearer`; not allowed with `none`.                                                   |
| `headers`                        | None     | Extra request headers as name-value strings.                                                                                    |
| `metric`                         | `cosine` | `cosine`, `dot_product`, or `euclidean`.                                                                                        |
| `maxBatchSize`                   | `1`      | Maximum inputs in one request.                                                                                                  |
| `timeoutMs`                      | `60000`  | Per-request timeout in milliseconds.                                                                                            |
| `queryPrefix` / `documentPrefix` | Empty    | Text prepended to queries or documents, for models requiring different instructions. Prefixes consume part of the input budget. |
| `singleInput`                    | `false`  | Send `input` as one string instead of an array. Requires `maxBatchSize: 1`.                                                     |
| `sendDimensions`                 | `false`  | Include `dimensions` in the request. Enable only if the service supports it.                                                    |
| `sendEncodingFormat`             | `false`  | Include `encoding_format: "float"`. Otherwise the service must return numeric vectors by default.                               |

All numeric limits must be positive. Control indexing concurrency with `--embedding-concurrency`; HTTP models use the existing cancellation and bounded retry behavior, including `Retry-After` for rate limits. Unsupported optional request fields are omitted by default.

### Existing indexes [#existing-indexes]

The model definition and resolved endpoint are saved with the index. Editing or removing the global model entry does not silently change an existing index's embedding space; CLI searches and refreshes use the saved definition, including after a daemon restart.

MCP requests and watcher updates that use the model also require the saved endpoint to match the one in the global entry. If you remove the entry or change its endpoint, they are rejected until the entry points to the saved endpoint again or you rebuild the index for the new endpoint.

To change the endpoint or a saved model field, such as limits, timeout, request format, or `auth`, update the global entry and rebuild explicitly.

`apiKeyEnv` and `headers` are the exceptions. zg reads both from the current global entry on each run and uses them only for requests to the endpoint configured there. While the endpoint stays the same, changes to either take effect without a rebuild. If you remove the global entry, zg uses neither. When a model has headers, `zg --config model set <model> --endpoint <url>` does not switch it to a different endpoint; edit the endpoint and headers together in the configuration file.

Changing the API key itself does not require a rebuild either. A key saved via `--api-key` takes precedence over `apiKeyEnv` and is kept when you rebuild for the same endpoint; pass a new `--api-key` when indexing to replace it. A rebuild for a different endpoint does not reuse the saved key. Pass `--api-key` for the new endpoint, or set the endpoint and `apiKeyEnv` in the global entry.

```bash
zg --index --rebuild --embedding http/my-embedding --allow-remote
```

An endpoint override that would mix embedding spaces is rejected. Built-in `local/` and `qwen/` models keep their existing configuration and defaults.
