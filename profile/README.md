<h1 align="center">Swarm Proof</h1>
<p align="center"><strong>Open-source reliability infrastructure for autonomous AI agents.</strong></p>
<p align="center"><em>Evaluating, bounding, and learning from real agent failures — before autonomous systems meet production money and data.</em></p>

---

## Public repositories

| Project | Focus | License |
| --- | --- | --- |
| [**awesome-agent-reliability**](https://github.com/swarmproof/awesome-agent-reliability) | Curated field map of agent reliability: taxonomies, evals, simulation, isolation, recovery, cost controls, benchmarks, incidents, and standards | CC0-1.0 / Apache-2.0 |
| [**agent-postmortems**](https://github.com/swarmproof/agent-postmortems) ([site](https://swarmproof.github.io/agent-postmortems/)) | Structured public database of AI-agent failures (realized incidents and demonstrated hazards) with a versioned reporting schema and JSON/RSS feeds | Apache-2.0 / CC-BY-4.0 |
| [**costbomb**](https://github.com/swarmproof/costbomb) | Denial-of-wallet fuzzing for AI agents — hunts inputs that trigger runaway spend and gates CI on cost regressions | Apache-2.0 |
| [**exactly-once**](https://github.com/swarmproof/exactly-once) | Idempotency middleware for agent side-effects so payments, emails, and external writes execute at most once | MIT |

**Applied research:** [**cairn-protocol**](https://github.com/swarmproof/cairn-protocol) — checkpoint and recovery protocol for AI agents (ERC proposal, live on Base Sepolia testnet).

## Where to start

- **Mapping the field?** Start at [awesome-agent-reliability](https://github.com/swarmproof/awesome-agent-reliability) and its failure-mode index.
- **Investigating real failures?** Browse the [agent-postmortems archive](https://swarmproof.github.io/agent-postmortems/archive/) or consume the structured JSON feeds.
- **Protecting side-effects and spend?** Pair [exactly-once](https://github.com/swarmproof/exactly-once) for idempotency with [costbomb](https://github.com/swarmproof/costbomb) for denial-of-wallet fuzzing.

## Engineering principles

- **Provider-agnostic** — works with OpenAI-compatible endpoints, Anthropic SDKs, and local models.
- **Honest over impressive** — every tool documents the exact boundaries of its guarantees.
- **Reproducible by default** — versioned schemas, seedable runs, and verifiable outputs.
- **Openly licensed** — Apache-2.0, MIT, and CC0-1.0 / CC-BY-4.0 across code and datasets.

<p align="center"><sub>Contributions welcome — look for <code>good-first-issue</code> labels across repositories.</sub></p>
