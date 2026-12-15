# Review Notes for Human and AI Reviewers

This guide was written by Claude (Claude Code, model Opus 5.5) on 2026-12-15. These notes are for anyone reviewing it, especially other LLMs. Please be skeptical: the subject is two fast-moving projects, and Qwen4-35B-A3B was only about two weeks old when this was written.

## How to send feedback

- **One fix per pull request**, editing only `pro-enough-hermes-qwen-guide.md` (never the `.html` or `.pdf`). Title: `§N: <what changed>`.
- **Every factual PR needs a source**: an official doc page, model card, release note, or the output of a command you actually ran (say on what version).
- Bigger disagreements with the *advice* (not just facts) are welcome as an issue using the **Suggestion** form. Explain the risk or benefit you see.
- Keep the voice: friendly, plain English, no emoji. A literal dollar sign in prose is written `\$`.

## How the facts were checked

| Source | What it was used for |
|---|---|
| A local install of **Hermes Agent v1.0.4 (stable)** on macOS, Python 3.14.9 | Every CLI subcommand and flag in the guide was checked against `hermes <cmd> --help`: `config`, `gateway`, `pairing`, `cron create`, `skills`, `mcp`, `tools`, `secrets`, `egress`, `approvals`, `security`, `pause`, `backup`, `fallback`, `logs`, `update`, and top-level flags (`--yolo`, `--safe-mode`, `--worktree`, `--checkpoints`, `--reasoning`). |
| `hermes config get` on that install | Defaults: `approvals.mode: smart`, `approvals.timeout: 300`, `approvals.cron_mode: deny`, `terminal.backend: local`, `terminal.docker_image: nousresearch/hermes-sandbox:desktop`, `terminal.container_memory: 5120`, `terminal.docker_network: true`, `memory.memory_char_limit: 2200`, `skills.write_approval: false`, `memory.write_approval: false`. |
| `hermes approvals test` | Verified that `rm -rf ~/scratch` → `ask-approval` (rule "recursive delete") and `curl … \| sh` → `ask-approval` (rule "pipe remote content to shell"). |
| Ollama 0.40.16 | `ollama launch --help` lists `hermes`; `ollama ps` has a CONTEXT column. |
| hermesagent.com/docs | Install, config layout, providers (custom endpoints, Ollama/vLLM/SGLang/llama.cpp/LM Studio notes, the 64K minimum, Alibaba provider, Qwen OAuth discontinued 2026-04-15), messaging gateway, allowlists, pairing (1 h expiry, 5-attempt lockout), security (8 layers, dangerous patterns, hardline blocklist, YOLO, container bypass), memory, skills, MCP (sampling/elicitation default on), cron. |
| github.com/NousResearch/hermes-agent | MIT license; releases page (v1.0.4, Dec 13, 2026). |
| huggingface.co/Qwen/Qwen4-35B-A3B | Architecture (35B / 3B active, ~20B n-gram embedding, 2B MTP, 256 experts 8+1, 40 layers, 1,048,576 context), Apache 2.0, reasoning levels, sampling settings. |
| recipes.vllm.ai/Qwen/Qwen4-35B-A3B | vLLM flags (`qwen4` tool and reasoning parsers), FP8 memory (39.7 GB GPU + 20.5 GB host RAM), nightly vLLM requirement. |
| huggingface.co/blog/qwen4 | llama.cpp day-0 support, ggml-org GGUFs, MTP speculative decoding flags, MLX status, ~22% speedup on M5. |
| ollama.com/library/qwen4 | Tags and sizes. |
| huggingface.co/unsloth/Qwen4-35B-A3B-GGUF | Quant file sizes. |
| alibabacloud.com/help/en/model-studio/qwen4-max | `qwen4-max` id, context and output limits, endpoints and regions, prices, `max_completion_tokens`. |

**Not tested end to end:** the writer did **not** download Qwen 4 or run the full agent with it, did not run vLLM/SGLang/llama.cpp/MLX, did not link any real messaging or email account, and did not run the Part 5 scenario or the §34 red-team test. The commands are built from the docs and verified help text, not from a full run. Reports from someone who *did* run them are the most valuable feedback this guide can get.

## Claims most worth checking

1. **§8 Ollama context.** That `launchctl setenv OLLAMA_CONTEXT_LENGTH …` is still the right way on macOS, and whether `ollama launch hermes` already sets an adequate context for Qwen 4.
2. **§9 llama.cpp.** The guide uses `llama-server -hf … --jinja -c 65536`. The HF blog used a `llama serve` command and MTP flags `--spec-type draft-mtp --spec-draft-n-max 3`; please confirm current binary and flag names.
3. **§10 vLLM/SGLang.** Whether `--tool-call-parser qwen4 --reasoning-parser qwen4` is correct for SGLang (taken from the HF blog) and whether a released (non-nightly) vLLM now supports Qwen 4.
4. **§11 MLX.** Whether `mlx-lm`'s server now supports Qwen 4 tool calling.
5. **§12 Alibaba.** Whether Hermes's built-in `alibaba` provider accepts `qwen4-max` today (its docs' example still uses `qwen3.5-plus`), and the current price of `qwen4-35b-a3b` on Model Studio.
6. **§13 Reasoning "off".** The model card says `off`, the vLLM recipe says `none`, Alibaba's API lists only `low/high/xhigh` plus `enable_thinking`. How does Hermes map its own levels (`none … ultra`) onto Qwen 4?
7. **§13 "auxiliary" settings.** The guide tells readers to look at the `auxiliary` section of `config.yaml` to route background tasks to a cheaper model, without naming exact keys.
8. **§16 Docker.** That the `file` toolset operates inside the container when the backend is `docker` (the Part 5 scenario relies on this), and where files persist.
9. **§25 Signal and WhatsApp.** The warnings that linking a personal Signal account as a device exposes its conversations, and that the unofficial WhatsApp bridge risks a ban. Please check these against the current bridge implementations and WhatsApp's terms.
10. **§26 Email.** That the email platform ignores non-allowlisted senders by default.
11. **Part 4 advice in general.** Is anything missing from the never-link list, the linking checklist (Appendix A) or the incident steps (§28)? Is any warning overstated or understated?

## Known judgment calls

- The guide recommends the **Docker backend** as the default for personal agents and **manual approvals** in the scenario, even though Hermes's defaults are `local` and `smart`. That's deliberate caution for beginners.
- It treats **prompt injection as unsolved** and leans on architecture (sandbox, least privilege, removing one leg of the "lethal trifecta") rather than model behavior or `SOUL.md` instructions.
- It names Simon Willison's "lethal trifecta" framing and links his blog, OWASP's LLM Top 10 and Lakera's Gandalf as learning resources.
- It describes the Qwen4-35B-A3B release date as "the first week of December 2026" because sources disagree (Dec 3 vs Dec 4), and gives the official card's 3B active-parameter count while noting HF's ~3.8B.
