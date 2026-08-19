# Jonathan Avni

Product leader and AI builder. 13+ years shipping developer APIs and payments infrastructure at Coinbase, Paxos, Pinterest, and Yahoo. I built and launched payments products that processed hundreds of billions of dollars in transaction volume, and developer APIs responsible for billions in revenue. Now building at the intersection of payments and AI agents.

## What I'm building

- [sigildex](https://github.com/sigildex/sigildex): approval records for AI agent skills. A local CLI (lock, check, diff) that records the exact bytes of a skill a human approved and flags when the installed copy drifts. [sigildex.ai](https://sigildex.ai) · [launch lessons](https://jonathanavni.com/blog/lessons-from-launching-sigildex)
- [tinychat](https://github.com/jonathanavni/tinychat): a 561M-parameter LLM trained from scratch for about $95. Tokenizer, pretraining, finetuning, deployment. [Live demo](https://tinychat-two.vercel.app)
- [tinybrain](https://github.com/jonathanavni/tinybrain): an AI service that earns and spends money on its own via the x402 payment protocol. It charges a penny per query and pays smarter models for help on harder questions. [Live demo](https://tinybrain.vercel.app)
- [deep-research-agent](https://github.com/jonathanavni/deep-research-agent): a LangGraph research agent with planning, sub-agent delegation, and human-in-the-loop approval
- [kuchiclaw](https://github.com/jonathanavni/kuchiclaw): a minimal personal agent framework. Ephemeral Docker containers, living file memory, filesystem IPC.
- Post-training experiments: four LoRA/DPO adapters published on [Hugging Face](https://huggingface.co/tuggspeedman-ai), with write-ups of what worked and what didn't

## How I work

Everything here is built with two coding agents. Claude Code is the orchestrator; Codex implements bounded slices and reviews everything adversarially before it merges. I open-sourced the skeleton of that workflow as [tinytandem](https://github.com/jonathanavni/tinytandem) and wrote up the method in [Two Models Today, Meta-Harnesses Tomorrow](https://jonathanavni.com/blog/two-models-today-meta-harnesses-tomorrow).

## Writing

I occasionally write up learnings from my projects and from watching teams operate in the AI and agentic payments space: [jonathanavni.com/blog](https://jonathanavni.com/blog). A good place to start is [Why x402 Has My Attention](https://jonathanavni.com/blog/why-x402-has-my-attention).

---

If you're building in this space, I'd love to connect: [jonathanavni.com](https://jonathanavni.com) · [LinkedIn](https://www.linkedin.com/in/jonathanavni) · [X](https://x.com/YOAVNI) · me@jonathanavni.com
