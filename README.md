# Ollama-AI-Build-with-Web-UI

## Purpose
Run a local, offline ChatGPT-style browser interface (`Open WebUI` on port `8080`) backed by `Ollama` (port `11434`) for training and study on Windows.

## Target Hardware
- **CPU:** Intel Core i5-12600KF (10 cores, 16 threads)
- **RAM:** 16 GB system RAM
- **GPU:** NVIDIA GeForce RTX 3060 Ti (8 GB VRAM)

## Model (`Huihui-Qwen3.5-9B-abliterated-GGUF`)
This setup uses [Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF](https://huggingface.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF) (`Q4_K_M`, ~5.63 GB) from [Hugging Face](https://huggingface.co/).

GGUF (GPT-Generated Unified Format) is a self-contained binary format for running quantized LLMs locally, packing model weights, tokenizer data, and metadata into a single memory-mappable file.

## Step 1: Install Ollama
1. Download the Windows installer (`OllamaSetup.exe`) from [Ollama](https://ollama.com).
2. Run `OllamaSetup.exe` and click **Install**—it installs per-user under `%LOCALAPPDATA%\Programs\Ollama`, adds `ollama` to `PATH`, and starts the background service.
3. Confirm the llama icon is running in the system tray, then open a new PowerShell window and verify:
   ```powershell
   ollama --version
   ```

## Step 2: Set Persistent VRAM and Keep-Alive Environment Variables
Set Flash Attention, 8-bit KV cache quantization, context length, and a 30-minute keep-alive timer as persistent Windows user environment variables so the model fits completely inside 8 GB VRAM without unloading every 5 minutes:

```powershell
setx OLLAMA_FLASH_ATTENTION 1
setx OLLAMA_KV_CACHE_TYPE q8_0
setx OLLAMA_CONTEXT_LENGTH 8192
setx OLLAMA_KEEP_ALIVE 30m
```

Because `setx` only applies to newly started processes, restart Ollama afterward so the running server inherits these values:

```powershell
Stop-Process -Name "ollama app","ollama" -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2
Start-Process "$env:LOCALAPPDATA\Programs\Ollama\ollama app.exe"
```

## Step 3: Pull the Model and Create the `qwen35-8k` Alias
1. Pull the `Q4_K_M` build from Hugging Face:
   ```powershell
   ollama pull hf.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF:Q4_K_M
   ```
2. Bake `PARAMETER num_ctx 8192` into a local wrapper alias (`qwen35-8k`). This reuses the already-downloaded weights (no duplicate storage) and overrides Ollama's desktop app context default:
   ```powershell
   Set-Content -Encoding UTF8 "$env:TEMP\Modelfile" "FROM hf.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF:Q4_K_M`nPARAMETER num_ctx 8192"
   ollama create qwen35-8k -f "$env:TEMP\Modelfile"
   ```
3. Run a quick load test and check `ollama ps` immediately (before the idle timeout):
   ```powershell
   ollama run qwen35-8k "ok"
   ollama ps
   ```
   Expected result on an 8 GB RTX 3060 Ti:
   ```text
   NAME                  ID            SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
   qwen35-8k:latest      08c46f16f582  5.6 GB    100% GPU     8192       llamacpp    29 minutes from now
   ```
   Keep the raw `hf.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF:Q4_K_M` entry in Ollama because `qwen35-8k` references its weights.

## Step 4: Install `uv` and Launch Open WebUI (No Docker)
1. Install `uv` using the full script URL:
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh | iex"
   ```
2. Close and reopen PowerShell so `uv` and `uvx` are on `PATH`, then verify:
   ```powershell
   uv --version
   ```
3. Create a persistent data directory (stores `webui.db`, local admin login, and chat history), back up your `Modelfile`, and start Open WebUI with Python 3.11 (first launch downloads ~1.7 GB of packages):
   ```powershell
   New-Item -ItemType Directory -Force -Path C:\open-webui-data | Out-Null
   Copy-Item "$env:TEMP\Modelfile" "C:\open-webui-data\Modelfile" -Force
   $env:DATA_DIR = "C:\open-webui-data"
   uvx --python 3.11 open-webui@latest serve
   ```
4. Open `http://localhost:8080`, create your local admin account, and select `qwen35-8k:latest` from the top-left model dropdown.
5. Set `qwen35-8k:latest` as the default for new chats under **Admin Panel → Settings → Models** (and optionally hide the raw `hf.co/...` entry in Open WebUI's UI list so it isn't selected by mistake).

## Step 5: One-Click Offline Launcher (`start-chat.bat`)
Save `start-chat.bat` on your desktop (make sure Windows File Explorer doesn't leave a hidden `.txt` extension on the end as `start-chat.bat.txt`):

```bat
@echo off
set DATA_DIR=C:\open-webui-data
set OFFLINE_MODE=true
set OLLAMA_FLASH_ATTENTION=1
set OLLAMA_KV_CACHE_TYPE=q8_0
set OLLAMA_CONTEXT_LENGTH=8192
set OLLAMA_KEEP_ALIVE=30m
uvx --offline --python 3.11 open-webui@latest serve --host 127.0.0.1 --port 8080
```

Close any earlier PowerShell window bound to port `8080`, double-click `start-chat.bat`, keep the terminal window open while studying, and browse to `http://127.0.0.1:8080`.

## Troubleshooting Notes
- **`13%/87% CPU/GPU` split at `16384` context:** At `16384`, the model plus KV cache hit `6.5 GB`, pushing 13% onto system RAM once Windows reserved desktop VRAM. Using the `qwen35-8k` alias (`num_ctx 8192`, `5.6 GB` total) moved execution back to `100% GPU`.
- **Desktop tray app overrides `OLLAMA_CONTEXT_LENGTH`:** Restarting picked up `OLLAMA_KEEP_ALIVE=30m`, while `CONTEXT` stayed at `16384` until `PARAMETER num_ctx 8192` was baked into the `Modelfile`.
- **Context size exceeded (e.g., `11094 tokens` vs. `4096`):** Open WebUI can inject large tool schemas on requests. Disable unused tools/integrations under the chat box or **Admin Panel → Settings**, or add `num_ctx` manually via **Controls** (sliders icon) → **Advanced Params** → **Add parameter +**.
- **`Jinja Exception: No user query found in messages.`:** Triggered by Qwen3.5's `multi_step_tool` template check when a request drops the plain `user` turn (context overflow, system-only background title generation, or native tool calling). Switch **Function Calling** from `Default` to `Legacy` in **Controls**, or strip `{{- raise_exception('No user query found in messages.') }}` from the exported template (`ollama show --template ...`) inside your `Modelfile`.
- **`uv` installer command fails:** Make sure the full script path (`https://astral.sh`) is used rather than the root domain.
- **`start-chat.bat` opens in Notepad:** Verify it wasn't saved as `start-chat.bat.txt` (`Rename-Item "\$HOME\Desktop\start-chat.bat.txt" "start-chat.bat"`).
- **`ollama ps` returns only headers:** If inside Ollama's `>>>` prompt, type `/bye` first; otherwise run a prompt immediately before `ollama ps` so the model is loaded in memory.
