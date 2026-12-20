# CrispTextAI

CrispTextAI is a Google Chrome Extension that provides seamless, privacy-first AI writing assistance via a persistent Chrome Side Panel. The extension empowers users to process text—either typed directly into the 
side panel or highlighted on any web page—with full control over where the AI runs.

Two engine modes:

1. OpenAI-compatible API: Bring your own endpoint and credentials (OpenAI, OpenRouter, or any self-hosted server).
2. Fully local, private AI: Run small language models directly in the browser on WebGPU via WebLLM — no account, no data leaving your device, works offline. Choose from curated presets (SmolLM2, Qwen3, Llama 3.2, 
Gemma, Phi, Mistral — from ~360 MB to ~6 GB) with one-click download and live progress. Downloaded models persist across browser restarts and load automatically on startup, and you can inspect or delete any downloaded model at any time.

Two primary writing tools:

1. Tone and Style Rewrites: Generates and presents multiple variant cards with filters (Professional, Concise, Warm) that users can instantly review, copy, or replace on the page.
2. Grammar and Spelling Corrections: Analyzes text for errors, presenting each proposed correction as an individual inline diff (with visual additions/deletions) and per-change accept/reject toggles.

Privacy-first by design: in local mode your text never leaves your device; in API mode it goes only to the endpoint you configure.
