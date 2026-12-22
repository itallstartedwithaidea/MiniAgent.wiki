# MiniAgent Wiki

**The Cowork Agent for Everything.** Train from Zero. Run Everywhere.

Built by [John Williams](https://github.com/itallstartedwithaidea) · 15+ years enterprise paid media · $48M+ annual ad spend

---

## Pages

- **[Quick Start](Quick-Start)** — Get running in 60 seconds
- **[GAQL Reference](GAQL-Reference)** — Google Ads Query Language cheat sheet
- **[PPC Math](PPC-Math)** — CPA, ROAS, CTR, impression share formulas
- **[Architecture](Architecture)** — Model, MCP servers, training pipeline
- **[Cross-Platform Terms](Cross-Platform-Terms)** — How Google/Meta/Microsoft/Amazon map to each other

---

## What's In This Repo

| Layer | What | Status |
|-------|------|--------|
| **Model** | 26M-145M param transformer (Llama-compatible) | ✅ Code complete |
| **Training** | Pretrain → SFT → LoRA → DPO → GRPO pipeline | ✅ Pretrain + SFT working |
| **MCP Servers** | 14 ad platforms | 🧩 Templates: most tools are placeholders. For a working Google Ads server use [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp) |
| **Skills** | 5 Claude Code / Codex / Gemini CLI skills | ✅ Complete |
| **Hub** | 14-platform normalized data connectors | ✅ Scaffolded |
| **Eval** | Ad-Bench, GAQL-Eval, PPC-Math benchmarks | ✅ Framework complete |
| **Weights** | Downloadable trained model | 🔧 Coming v0.3.0 |

## Links

- [Repository](https://github.com/itallstartedwithaidea/MiniAgent)
- [Issues](https://github.com/itallstartedwithaidea/MiniAgent/issues)
- [Discussions](https://github.com/itallstartedwithaidea/MiniAgent/discussions)
- [ahmeego.com](https://ahmeego.com)

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
