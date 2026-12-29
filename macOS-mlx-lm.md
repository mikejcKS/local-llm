# Local LLM Stack on macOS: `mlx-lm` + Open WebUI

This guide documents how to run **`mlx_lm.server`** and **Open WebUI** persistently on macOS using native `launchd` agents (`~/Library/LaunchAgents/`), with dedicated ports, proper environment variables, and curated abliterated MLX models.

---

## Architecture Overview

| Service | Port | LaunchAgent Label | Plist Path |
| :--- | :--- | :--- | :--- |
| **Open WebUI** | `8080` | `com.local.open-webui` | `~/Library/LaunchAgents/com.local.open-webui.plist` |
| **`mlx_lm.server`** | `8081` | `com.local.mlx-lm` | `~/Library/LaunchAgents/com.local.mlx-lm.plist` |

* **Why separate ports?** Both `mlx_lm.server` and Open WebUI default to port `8080`. Moving `mlx_lm.server` to port `8081` prevents collisions and ensures Open WebUI does not accidentally query itself on `/v1/models`.
* **Why custom `launchd` plists instead of `brew services`?** Modern Homebrew generates `sh.brew.mlx-lm.plist` dynamically from the formula on start and overwrites manual edits to `ProgramArguments`. Using a custom `com.local.mlx-lm.plist` preserves custom flags (like `--port 8081`) and `EnvironmentVariables` across restarts and `brew upgrade`.

---

## 1. Configure `mlx_lm.server` on Port `8081`

### 1.1 Stop Homebrew's Default Service
Ensure Homebrew's managed `sh.brew.mlx-lm` service is stopped so it does not hold port `8080`:

```bash
brew services stop mlx-lm
sudo brew services stop mlx-lm 2>/dev/null
```

### 1.2 Create `~/Library/LaunchAgents/com.local.mlx-lm.plist`
Create a persistent `LaunchAgent` that launches `mlx_lm.server` on port `8081` with `HOME` and Homebrew `PATH` configured so Hugging Face cache paths and CLI helpers resolve properly:

```bash
cat << 'EOF' > ~/Library/LaunchAgents/com.local.mlx-lm.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.local.mlx-lm</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/opt/mlx-lm/bin/mlx_lm.server</string>
    <string>--port</string>
    <string>8081</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>HOME</key>
    <string>/Users/michael</string>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
  </dict>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>StandardOutPath</key>
  <string>/opt/homebrew/var/log/mlx-lm.log</string>
  <key>StandardErrorPath</key>
  <string>/opt/homebrew/var/log/mlx-lm.log</string>
</dict>
</plist>
EOF
```

> **Optional Preload:** Leave `--model` out of `ProgramArguments` to load and swap models dynamically on demand from Open WebUI. To lock the server to a single model at startup, add `<string>--model</string>` and `<string>mlx-community/your-model-id</string>` inside `<array>`.

### 1.3 Load and Verify `mlx_lm.server`

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.mlx-lm.plist
```

Verify the server is listening on `8081` and serving `/v1/models`:

```bash
lsof -nP -iTCP:8081 -sTCP:LISTEN
curl http://localhost:8081/v1/models
```

*(Note: Curling the root `http://localhost:8081` returns `Not Found` because `mlx_lm.server` only serves `/v1/...` routes.)*

---

## 2. Configure Open WebUI on Port `8080`

### 2.1 Stop Any Manual Terminal Instance
If `open-webui serve` is running interactively in a terminal tab, stop it with `Ctrl+C` to free port `8080`.

### 2.2 Create `~/Library/LaunchAgents/com.local.open-webui.plist`
Create a `LaunchAgent` that runs `uvx --python 3.12 open-webui@latest serve` inside `/Users/michael/.open-webui`:

```bash
cat << 'EOF' > ~/Library/LaunchAgents/com.local.open-webui.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.local.open-webui</string>
  <key>WorkingDirectory</key>
  <string>/Users/michael/.open-webui</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/uvx</string>
    <string>--python</string>
    <string>3.12</string>
    <string>open-webui@latest</string>
    <string>serve</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>DATA_DIR</key>
    <string>/Users/michael/.open-webui</string>
    <key>WEBUI_SECRET_KEY_FILE</key>
    <string>/Users/michael/.open-webui/.webui_secret_key</string>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/Users/michael/.local/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
  </dict>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>StandardOutPath</key>
  <string>/tmp/open-webui.log</string>
  <key>StandardErrorPath</key>
  <string>/tmp/open-webui.log</string>
</dict>
</plist>
EOF
```

### 2.3 Load and Verify Open WebUI

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.open-webui.plist
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

---

## 3. Connect Open WebUI to `mlx_lm.server`

1. Open Open WebUI at **`http://localhost:8080`**.
2. Navigate to **Admin Panel > Settings > Connections**.
3. If you are not running Ollama locally, toggle **OFF** the **Ollama API** connection so colon-tagged models do not clutter your model selector or stall requests.
4. Edit the OpenAI-compatible connection (`models/0`):
   * **URL:** `http://localhost:8081/v1`
   * **API Key:** `sk-no-key` *(placeholder string so Open WebUI sends a valid `Authorization: Bearer` header)*
   * **Endpoint Type:** Leave on **Chat Completions** (`/v1/chat/completions`), not Responses API.
5. Under **Model IDs**, add exact Hugging Face `owner/repo` IDs (no `huggingface.co/` prefix and no `:tag` suffix) and press **Enter**.
6. Click **Save** and click the **Refresh/Verify** icon next to the URL.
7. *(Recommended)* Under **Admin Panel > Settings > Interface**, turn **OFF** **Title Generation** and **Tags Generation** so Open WebUI does not queue extra background GPU requests while a model is loading.

---

## 4. Adding & Running Abliterated MLX Models

### 4.1 Curated Abliterated Models (64GB Unified Memory)
Paste any of these exact `owner/repo` IDs into Open WebUI's **Model IDs** list (under the `http://localhost:8081/v1` connection):

| Exact Repo ID (`owner/repo`) | Quantization | Approx. Memory | Notes |
| :--- | :--- | :--- | :--- |
| `mlx-community/Huihui-Qwen4-35B-A3B-abliterated-oQ6e-mtp` | 6-bit MoE | ~28 GB | Fast active-parameter MoE architecture |
| `mlx-community/glm-4.7-flash-abliterated-8bit` | 8-bit | ~31.8 GB | High-precision 30B-class reasoning/chat |
| `mlx-community/Qwen3.6-27B-AEON-Ultimate-Uncensored-BF16-mlx-8Bit` | 8-bit | ~29 GB | Strong 27B dense model |
| `mlx-community/phi-4-abliterated-4bit` | 4-bit | ~8.5 GB | Lightweight, fast 14B option |
| `mlx-community/Qwen3-8B-abliterated-v2-mxfp4` | 4-bit (`mxfp4`) | ~5 GB | Ultra-fast 8B general/coding model |

> **Format Rule:** Always use `owner/repo` format (for example, `mlx-community/Qwen3-8B-abliterated-v2-mxfp4`). Do **not** use GGUF repos, `huggingface.co/` URL prefixes, or Ollama `:tag` suffixes (`model:tag`), as `mlx_lm.server` only loads MLX safetensors models.

### 4.2 Pre-Download & Test Models Before Chatting
Large models (28–32 GB) take time to download on first use, which makes Open WebUI appear hung if triggered from the browser. Pre-download in Terminal first, or trigger and verify via `curl`:

```bash
# Option A: Pre-download directly to ~/.cache/huggingface/hub
/opt/homebrew/bin/hf download mlx-community/Qwen3-8B-abliterated-v2-mxfp4

# Option B: Trigger download + verify chat completion endpoint directly
curl -N http://localhost:8081/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen3-8B-abliterated-v2-mxfp4",
    "messages": [{"role": "user", "content": "Say hello in 5 words."}],
    "max_tokens": 30
  }'
```

### 4.3 Convert & Quantize Any Hugging Face Model Locally
If a model does not have an `mlx-community` conversion yet, convert it locally (stick to source models up to ~32B parameters on a 64GB Mac so unquantized weights fit in memory):

```bash
/opt/homebrew/opt/mlx-lm/bin/python -m mlx_lm.convert \
  --hf-path huihui-ai/Huihui-Qwen3-32B-abliterated \
  --mlx-path ~/models/Huihui-Qwen3-32B-abliterated-4bit \
  -q --q-bits 4 --q-group-size 64
```

To use a locally converted model in Open WebUI, add its full expanded path (e.g., `/Users/michael/models/Huihui-Qwen3-32B-abliterated-4bit`—do not use `~`) to **Model IDs**.

---

## 5. Service Management Reference

### Restart Services (Apply Plist Edits or Pull `@latest` Open WebUI)

```bash
launchctl kickstart -k gui/$(id -u)/com.local.mlx-lm
launchctl kickstart -k gui/$(id -u)/com.local.open-webui
```

### Unload and Reload After Modifying a `.plist` File

```bash
launchctl bootout gui/$(id -u)/com.local.mlx-lm
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.mlx-lm.plist

launchctl bootout gui/$(id -u)/com.local.open-webui
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.open-webui.plist
```

### Tail Live Logs

```bash
tail -f /opt/homebrew/var/log/mlx-lm.log
tail -f /tmp/open-webui.log
```

---

## 6. Troubleshooting & Debugging Guide

### Inspect Listening Ports and Processes
List all active listening TCP ports and resolve PIDs to full command-line arguments:

```bash
sudo lsof -nP -iTCP:8080,8081 -sTCP:LISTEN
ps -fp $(lsof -t -nP -iTCP:8080 -sTCP:LISTEN)
ps -fp $(lsof -t -nP -iTCP:8081 -sTCP:LISTEN)
```

### Inspect Loaded `launchd` Jobs
Check registered services and verify the exact `.plist` path and `ProgramArguments` loaded into memory:

```bash
launchctl list | grep -E "mlx|open-webui|brew"
launchctl print gui/$(id -u)/com.local.mlx-lm | grep -i -E "path =|program arguments" -A 5
launchctl print gui/$(id -u)/com.local.open-webui | grep -i -E "path =|program arguments" -A 5
```

### Common Issues Resolved

| Symptom / Error | Root Cause | Resolution |
| :--- | :--- | :--- |
| `homebrew.mxcl.mlx-lm.plist` does not exist, or manual port edits get wiped | Newer Homebrew uses `sh.brew.mlx-lm.plist`, creates it dynamically on `start`, and deletes it on `stop`. | Stop `brew services stop mlx-lm` and manage `mlx_lm.server` via `~/Library/LaunchAgents/com.local.mlx-lm.plist`. |
| `mlx_lm.server` still listens on `8080` after editing `.plist` | `launchd` caches job definitions in memory until reloaded, or a second `sh.brew.mlx-lm` instance is still running. | Stop Homebrew's service and run `launchctl bootout` followed by `launchctl bootstrap` on `com.local.mlx-lm.plist`. |
| `External Error: {'message': 'Missing bearer authentication in header', 'type': 'invalid_request_error'}` (`500` on `/openai/models/0`) | Open WebUI's connection URL was pointing to port `8080` (calling Open WebUI's own `/v1/models` endpoint, which requires auth) or missing a Bearer header. | Set the Open WebUI connection URL to `http://localhost:8081/v1` and set **API Key** to `sk-no-key`. |
| `curl http://localhost:8081` returns `Not Found` | `mlx_lm.server` does not define a root `/` handler. | Query `http://localhost:8081/v1/models` or `http://localhost:8081/v1/chat/completions`. |
| `OSError: [Errno 30] Read-only file system: '/.webui_secret_key'` | `launchd` defaults to `/` (macOS's read-only system volume) as the working directory when `WorkingDirectory` is omitted. | Set `<key>WorkingDirectory</key>` and `WEBUI_SECRET_KEY_FILE` inside `/Users/michael/.open-webui` in `com.local.open-webui.plist`. |
| `KeyError: 'Session not found'` in `/tmp/open-webui.log` and UI hangs on chat | Open WebUI restarted in the background while the browser tab still held an expired Socket.IO session. | Hard-refresh the Open WebUI browser tab (`Cmd + Shift + R`). |
| Chat hangs or errors when selecting colon-tagged or GGUF models (`qwen4:35b-a3b-mlx-bf16`, `huggingface.co/...:Q5_K_XL`) | `mlx_lm.server` only accepts Hugging Face `owner/repo` MLX safetensors IDs; Ollama tags and GGUF files fail or route to a non-running Ollama backend. | Disable Ollama in **Connections** and add/select exact `mlx-community/<repo>` IDs under the `http://localhost:8081/v1` connection. |
| First chat request hangs for minutes | `mlx_lm.server` is downloading multi-GB model weights from Hugging Face on demand, or Open WebUI queued background title/tag requests. | Pre-download weights in Terminal via `hf download` or `curl`, and disable **Title Generation** and **Tags Generation** in **Interface** settings. |
