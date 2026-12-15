# HermesQwenPE — The "Pro Enough" Guide to Hermes Agent with Qwen 4

A friendly, practical, zero-gatekeeping guide to running **Hermes Agent** (Nous Research's open-source agent) with **Qwen 4** (Qwen4-35B-A3B locally, or Qwen4-Max in the cloud): the best setup for your hardware, the tricks that make it fast and reliable, and plain warnings about what you give away each time you link an account.

## Files in This Repository

- **[`pro-enough-hermes-qwen-guide.md`](pro-enough-hermes-qwen-guide.md)** — Full Markdown source (with Mermaid diagrams, tables and exercises).
- **[`pro-enough-hermes-qwen-guide.html`](pro-enough-hermes-qwen-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-hermes-qwen-guide.pdf`](pro-enough-hermes-qwen-guide.pdf)** — Ready-to-share PDF version.
- **[`REVIEW_NOTES.md`](REVIEW_NOTES.md)** — Notes for human and AI reviewers: what was verified and how, what wasn't, and the claims most worth checking.

## What's Inside

1. **Part 1: The Big Picture** — What Hermes Agent is (and a 90-second history), what Qwen 4 is (35B-A3B and Max, MoE, thinking modes), how an agent loop works, local vs. cloud, and a hardware reality check with real build sizes.
2. **Part 2: Setup** — Installing Hermes, the `~/.hermes` layout, and five ways to run Qwen 4: Ollama, llama.cpp/GGUF, vLLM or SGLang, MLX on Apple Silicon, and Qwen4-Max on Alibaba Cloud. Then tuning (reasoning effort, sampling, context, output limits) and first-run smoke tests.
3. **Part 3: The Everyday Toolbelt** — Toolsets, terminal backends (and why Docker), approvals and YOLO mode, memory and SOUL.md, skills, MCP servers, cron, and safety nets (checkpoints, worktrees, backups, pause).
4. **Part 4: Linking Accounts Safely** — The lethal trifecta and prompt injection, the ground rules and the never-link list, Telegram/Discord/Slack/Signal/WhatsApp, email, calendars, drives, GitHub and browsers, secrets, and an incident checklist.
5. **Part 5: Maya's Research Assistant** — A running scenario: a locked-down agent in a container that answers on Telegram, summarizes papers with a custom skill, sends a weekday digest, and gets red-teamed by its owner.
6. **Part 6: Going Further and Fixing Things** — Mixing local and cloud models, updating and auditing, and a "Something broke, now what?" troubleshooting playbook.
7. **Appendix A:** The "Pro Enough" Hermes and Qwen 4 Cheat Sheet (including a printable linking checklist).
8. **Appendix B:** A–Z Glossary.
9. **Appendix C:** Where to Learn More.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py pro-enough-hermes-qwen-guide.md
```

## Read It Online

The latest edition of every guide in the series is at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Hermes Agent and Qwen 4 both change fast, so corrections are especially welcome: new versions, renamed config keys, new model tags, changed prices. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-hermes-qwen-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) and, if you're reviewing the advice as a whole, [`REVIEW_NOTES.md`](REVIEW_NOTES.md).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
