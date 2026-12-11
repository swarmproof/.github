<h1 align="center">Swarm Proof</h1>
<p align="center"><strong>Trust infrastructure for the agent economy.</strong></p>
<p align="center"><em>Software is increasingly consumed by agents, not humans. Swarm Proof builds the open-source tooling that makes that safe — before real agents (and real money) arrive.</em></p>

---

## The toolkit

*What happens when autonomous agents meet real systems and real money — and how do we make it safe?*

| Project | What it does |
| --- | --- |
| [**awesome-agent-reliability**](https://github.com/swarmproof/awesome-agent-reliability) | Reliability engineering for autonomous AI agents: evaluating, stress-testing, recovering, and hardening production systems |
| [**agent-postmortems**](https://github.com/swarmproof/agent-postmortems) | A structured incident database + post-mortem standard for real agent failures in the wild |
| [**costbomb**](https://github.com/swarmproof/costbomb) | Denial-of-wallet fuzzing — find the inputs that make your agent spend $500 to answer a $0.05 question |
| [**exactly-once**](https://github.com/swarmproof/exactly-once) | Idempotency middleware so agent side-effects — payments, emails, onchain txs — fire exactly once |

Applied case study: [**cairn-protocol**](https://github.com/swarmproof/cairn-protocol) — state-recovery for agents.

## Where to start

- **Mapping the space?** → start at [awesome-agent-reliability](https://github.com/swarmproof/awesome-agent-reliability).
- **Studying real agent failures?** → browse [agent-postmortems](https://github.com/swarmproof/agent-postmortems).
- **Agents that move money?** → drop in [exactly-once](https://github.com/swarmproof/exactly-once) and fuzz spend with [costbomb](https://github.com/swarmproof/costbomb).

## Principles

**Provider-agnostic** (any OpenAI-compatible endpoint + Anthropic SDK, local-model friendly) · **honest over impressive** (we document the boundaries of our guarantees) · **watchable & reproducible** (seedable runs, screenshot-worthy reports) · **open-source licensed** (Apache-2.0, MIT, and CC0-1.0).

<p align="center"><sub>Contributions welcome — every repo ships with seeded <code>good-first-issue</code>s.</sub></p>
