# Ollama-AI-Build-with-Web-UI

## Purpose
To build a AI agent that responds similar to Chatgpt OPENAI model on local Web Interface for training purposes.


## Model (Huihui-Qwen3.5-9B-abliterated-GGUF)
I will be using the following model found on HuggingFace GitHub -- [https://huggingface.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF](url)

You can use [https://huggingface.co/](url) to find all sorts of custom-built LLMs that can run on your hardware.

The site contains GGUF (GPT-Generated Unified Formats).
GGUF is a self-contained binary format for running quantized large language models (LLMs) locally, packing weights, tokenizer info, and metadata into a single memory-mappable file.


## Step 1: Install Ollama

1. Grab the Windows installer from the Ollama download page [https://ollama.com/](url) (OllamaSetup.exe).
2. Run OllamaSetup.exe and click Install—it installs per-user under %LOCALAPPDATA%\Programs\Ollama, adds ollama to your PATH, and starts the background service automatically.
3. Open a new PowerShell window and run ollama --version to verify Ollama Version

## Step 2: Set Flash Attention and 8-bit KV cache quantization to be persistent in User Enviroment

Set Flash Attention and 8-bit KV cache quantization as persistent user environment variables in PowerShell.
This sets the VRAM flags so longer chats stay available within my 8 GB NVIDIA RTX 3060 Ti GPU

1. setx OLLAMA_FLASH_ATTENTION 1
2. setx OLLAMA_KV_CACHE_TYPE q8_0

## Step 3: Install Build from HuggingFace.co\

We've selected Huihui-Qwen3.5-9B-abliterated-GGUF:Q4_K_M for our machine
Run the following to install
1. ollama pull hf.co/Abiray/Huihui-Qwen3.5-9B-abliterated-GGUF:Q4_K_M
