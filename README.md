# LocalMind AI

Personal AI workspace by Balaji Palani. Live: https://balagpt.onrender.com

![LocalMind AI — Frost glass welcome screen](docs/screenshot.svg)

A quiet, premium AI assistant: minimal surface, everything else hidden in menus. Themes: Auto (Porcelain day / Dark glass night), Porcelain, Dark glass and Frost glass. General Sans, Zodiak italic headline, IBM Plex Mono for model and route labels.

Chat with Groq cloud models (GPT-OSS, Qwen) or local Ollama models when running on your own machine. Conversations persist in SQLite, streaming replies, optional live web search, document attach, personas/modes, voice dictation and read-aloud, Markdown export, master-password lock with a sandboxed recruiter demo.

Honest notes: cloud models send prompts to Groq and free-tier rate limits apply. Local Ollama models stay on your machine. Render free tier cold-starts after idle and its disk is ephemeral, so cloud chat history can reset on redeploy; export backups from Admin.

Run locally: `./start.sh` (frontend + backend + Ollama). Deploy: Render free, `GROQ_API_KEY` env var.
