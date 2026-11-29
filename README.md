# p-layer

[![PyPI version](https://img.shields.io/pypi/v/p-layers?color=blue)](https://pypi.org/project/p-layers/)
[![Python](https://img.shields.io/pypi/pyversions/p-layers)](https://pypi.org/project/p-layers/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-205%20passed-green)](tests/)

**Persistent memory for AI agents with rules enforced in code, not prompts.**

🌏 [한국어 (README.ko.md)](README.ko.md)

`p-layer` (`pip install p-layers`) is a **zero-dependency** local-first memory store, MCP server, and read-only 2D/3D memory graph UI for AI agents. Every entry lives in an explicit governance layer (`P0`–`P6`) checked on every write, history is superseded rather than destroyed, every mutation and refused write is audited, and retrieval fuses SQLite FTS5 with versioned embeddings—with full behavioral parity on PostgreSQL (`PgStore`).

<p align="center">
  <img src="examples/p-layer-demo.gif" width="860" alt="p-layer ui — 3D/2D governed memory graph, live SSE write-denial audit, and provenance inspector">
</p>

*Real `p-layer ui` capture (strictly read-only `?mode=ro` on `127.0.0.1`, synthetic demo store): orbiting the `P0`–`P6` & ontology graph, catching a live SSE `DENIED` alert when an MCP caller (`tool:p_layer`) tries to mutate `P0`, inspecting provenance metadata, and morphing to `2D Map` with live filtering.*

---

## Why p-layer?

Giving an agent long-term memory is easy. Keeping that memory trustworthy after 1,000 sessions is the hard part. Most agent memory stores fail in three ways:

1. **Flat authority.** A stray observation from a coding session sits at the same level as a security rule.
2. **Prompt-only rules.** "Never overwrite policy" lives in markdown that the agent itself can edit or ignore.
3. **Silent mutation & bloat.** Entries get overwritten or deleted with no trail, and raw logs bury real decisions.

`p-layer` enforces **governance first, retrieval second**:

| Capability | How `p-layer` enforces it |
|---|---|
| **Layered ACLs (`P0`–`P6`)** | Every write, update, forget, and rollback checks the *caller* (`who`) against `LAYER_WRITERS`; unauthorized writes raise `WriteDenied` and log `denied=1` to `audit_log`. |
| **Supersede, never delete** | `forget` and `update` mark `superseded_by` instead of deleting rows—recall stops surfacing stale entries while full lineage stays queryable. |
| **Hybrid recall + additive rerank** | Standalone FTS5 (sanitized queries + Korean/CJK substring & particle fallback) fused via RRF with versioned embeddings (`OllamaEmbedder` or offline `HashEmbedder`), then nudged by bounded additive confidence, recency, and TTL boosts. |
| **Typed ontology & RCA** | 11 relation types (`caused`, `fixed_by`, `depends_on`, `implements`, etc.) with type constraints and cycle-safe `explore` / `trace` / `rca` / `closure`. |
| **Read-only 2D/3D UI (`p-layer ui`)** | Loopback-only HTTP + SSE server (`?mode=ro` + `PRAGMA query_only=ON`) to inspect layers, ontology links, and live write denials. |
| **SQLite + PostgreSQL parity** | Single-file `Store` and shared-DB `PgStore` (`pg_trgm` + optional `pgvector`) verified by the same parity test suite. |

---

## Quickstart (2 Minutes)

```bash
pip install p-layers

# 1. Initialize a store (single SQLite file, zero external services)
p-layer --db ~/.p_layer/memory.db --embed hash init

# 2. Record a decision in P5 (default writable layer)
p-layer --db ~/.p_layer/memory.db --embed hash remember \
  "Switched checkout billing from Stripe bridge to PortOne v2" \
  --type decision --source architecture-adr
# -> ✓ saved #1 (decision, P5)

# 3. Recall with provenance (--why shows source, session, and timestamp)
p-layer --db ~/.p_layer/memory.db --embed hash recall "PortOne" --why
# -> [0.017] (decision, P5) Switched checkout billing... | source=architecture-adr session=none created=...

# 4. Assemble bounded startup context (canonical rules first, then relevant memories)
p-layer --db ~/.p_layer/memory.db --embed hash context "PortOne webhook retry"

# 5. Layer ACL enforcement in action: an MCP tool caller cannot write to P0
p-layer --db ~/.p_layer/memory.db --embed hash remember \
  "Disable webhook signature checks" --layer P0 --who tool:p_layer
# -> raises WriteDenied and records denied=1 in audit_log

p-layer --db ~/.p_layer/memory.db audit --denied-only
p-layer --db ~/.p_layer/memory.db --embed hash doctor
p-layer --db ~/.p_layer/memory.db ui   # http://127.0.0.1:8765/ (read-only 2D/3D graph)
```

> **Embedder modes:** `--embed hash` runs offline FTS5-only (`HashEmbedder` sets `semantic = False` so pseudo-random vectors never pollute RRF rankings). For local semantic embeddings, omit `--embed` (defaults to `ollama` with `nomic-embed-text`) or set `P_LAYER_EMBED=ollama` and `EMBED_MODEL=bge-m3`.

---

## Connect via MCP

`p-layer serve` runs a zero-dependency newline-delimited JSON-RPC 2.0 MCP server over `stdio`. Call `context` at the start of a session to inject canonical rules and task-relevant memories inside a character budget.

### Claude Code / Claude Desktop / Cursor / Antigravity

Add to your `mcpServers` config (omitting `P_LAYER_DB` defaults to `~/.p_layer/memory.db`; if you set `P_LAYER_DB` in JSON `env`, pass an **absolute path** because JSON `env` values are not shell-expanded):

```json
{
  "mcpServers": {
    "p-layer": {
      "command": "p-layer",
      "args": ["serve"],
      "env": {
        "P_LAYER_EMBED": "hash"
      }
    }
  }
}
```

### opencode (`opencode.json` / `opencode.jsonc`)

See [`examples/opencode-p-layer.jsonc`](examples/opencode-p-layer.jsonc):

```json
{
  "mcp": {
    "p-layer": {
      "type": "local",
      "command": ["python3", "-m", "p_layer", "serve"],
      "env": {
        "P_LAYER_DB": "/absolute/path/to/.p_layer/memory.db",
        "P_LAYER_EMBED": "ollama"
      }
    }
  }
}
```

### Exposed MCP Tools (14)

| Category | Tools |
|---|---|
| **Startup & Context** | `context` (rules + query-relevant memories within `budget_chars`), `assemble` (rules + recent) |
| **Memory Lifecycle** | `remember`, `recall`, `update`, `forget`, `memory_stats`, `memory_audit` |
| **Snapshots** | `snapshot_create`, `snapshot_rollback` *(partial for `tool:p_layer`; skips protected layers)* |
| **Ontology Graph** | `graph_explore`, `graph_trace`, `graph_rca` *(incident `caused` / `fixed_by` chains)* |
| **Maintenance** | `consolidate` *(episodic → semantic digests)* |

---

## `P0`–`P6` Layer Governance & Trust Boundary

Every entry belongs to a layer defined in [`p_layer/store.py`](p_layer/store.py). Lower layer numbers carry higher authority:

| Layer | Authority | Purpose | Allowed Writers (`LAYER_WRITERS`) |
|---|---|---|---|
| **P0** | `100` | Constitutional rules & invariants | `system` |
| **P1** | `80` | Agent identity, voice & persona | `system` |
| **P2** | `60` | Raw session logs & episodes | `system`, `gateway`, `cron` |
| **P3** | `50` | Tool, sensor & API integrations | `system`, `gateway`, `cron` |
| **P4** | `40` | Learned skills, workflows & runbooks | `system`, `cron`, `agent`, `manual` |
| **P5** | `30` | Compiled knowledge & decisions *(default)* | `system`, `cron`, `agent`, `manual`, `tool` |
| **P6** | `20` | Incidents, postmortems & fixes | `system`, `cron`, `agent`, `manual`, `tool` |

### Key Governance Guarantees

- **Caller-checked mutations (`who`)**: `remember`, `update`, `forget`, and `snapshot_rollback` authorize the *caller*, never the original entry author.
- **Pinned MCP identity**: MCP clients always execute as `who="tool:p_layer"`, so they can write to `P5`/`P6`, are rejected with `WriteDenied` on `P0`–`P4`, and perform *partial* rollbacks that leave protected layers intact (reporting `skipped_protected` in the reply and `audit_log`).
- **Human review gate (`p-layer gate`)**: Ontology changes in `P0` follow an idempotent state machine: `propose` → `approve` *(human gate)* → `apply` / `deprecate` / `retire`, plus `validate` and `fresh`.
- **Trust boundary & scope**: The caller identity is fixed by the transport, not chosen by the LLM. Local shell, Python, and CLI callers default to `system` (with `--who` for attribution) because anyone with direct shell/filesystem access can already touch the SQLite file. Likewise, `p-layer` protects the **memory store**; host file edits and shell commands must still be gated by your agent harness (e.g., tool deny rules or `PreToolUse` hooks).

---

## Architecture & Python API

### Hybrid Recall & Additive Rerank

`Store.recall()` combines sanitized FTS5 (`knowledge_fts`, with escaped `LIKE` fallback for Korean/CJK substrings and particle stems) and versioned cosine vector search via Reciprocal Rank Fusion (`rrf_fuse`), then applies bounded additive boosts (`RerankConfig`) and type diversification:

```
rerank_score = raw_rrf + confidence_boost + recency_boost + ttl_boost
```

Because boosts are additive and small relative to RRF (~`0.016`), a high-relevance entry with low initial confidence is never zeroed out the way multiplicative scoring (`rrf × confidence × freshness`) used to do:

```python
from p_layer import RerankConfig, Store

store = Store("~/.p_layer/memory.db", embedder="hash")
store.add_knowledge("PortOne v2 requires HMAC-SHA256 webhook checks", type="decision", layer="P5")

config = RerankConfig(
    confidence_gain=0.001,     # default: 0.0005 around confidence_center=0.5
    recency_gain=0.0005,       # default: 0.0002 over recency_window_days=30.0
    recency_window_days=7.0,
)
hits = store.recall("webhook", limit=5)
```

Pass `RerankConfig(enabled=False)` to `rrf_fuse()` if you explicitly need legacy multiplicative scoring.

### Read-Only 2D/3D Memory Graph UI (`p-layer ui`)

`p-layer ui` serves a self-contained web visualizer with zero CDN or static-asset dependencies:

- Opens SQLite strictly read-only (`?mode=ro` + `PRAGMA query_only=ON`).
- Binds to `127.0.0.1:8765` by default (non-loopback hosts require `--allow-remote`).
- Supports `Governed`, `Ontology`, and `All (+History)` modes, `3D Orbit` ↔ `2D Map` morphing, FTS5 + Korean/CJK live filtering, full provenance & neighbor inspection, and real-time SSE (`/api/events`) `audit_log` updates.

### Ops, Drift Detection & Migration

- **Maintenance (SQLite)**: `consolidate` (compress episodes into `P5` insights), `compile-wiki` (render per-layer markdown pages + `INDEX.md`), `reembed` (versioned vector backfill without corrupting active vectors), `contradictions` (overlapping rules & cross-layer duplicates), and `drift-report` (read-only weekly baseline comparison).
- **Migration**: `import-drewgent`, `import-rules`, and `import-incidents` bring existing stores and markdown vaults into `p-layer`. `p_layer.drewdb` can also wrap an existing `knowledge.db` in place under WAL + busy-timeout governance.
- **PostgreSQL (`p_layer.pgstore.PgStore`)**: Shares the core store contract and parity tests (`pg_trgm` `ILIKE` for CJK, optional `pgvector`).

---

## Evaluation & Benchmarks

Run the built-in evaluation harness (compares hybrid recall@k against a quote-stripped OR-join FTS5 baseline and verifies all **30 `(layer × writer)` ACL cases** at `pass_rate: 1.0`):

```bash
python3 -m p_layer eval examples/suite.example.json
```

Reproducible external benchmarks in [`benchmarks/`](benchmarks/):

| Benchmark | Setup | Result | Notes |
|---|---|---|---|
| [**LongMemEval**](benchmarks/longmemeval/README.md) | 500 questions (470 scored / 30 abstained) | **0.9511** session recall@10 (`hash`, offline)<br>**0.9894** session recall@10 (`bge-m3`, session) | Uncovered & fixed FTS5 trailing-`?` crash and hash-noise fusion degradation |
| [**LoCoMo**](benchmarks/locomo/README.md) | 10 conversations (1,540 non-adversarial QA) | **0.5429** evidence recall@10 (`hash`) | Honest analysis of lexical-zero indirect turns (`0/282` single-hop overlap) |

---

## Development & Package Info

- **PyPI:** `p-layers` · **Package:** `p_layer` · **CLI:** `p-layer` · **License:** [MIT](LICENSE)
- **Run tests locally** (zero external dependencies, no network required):

```bash
python3 -m unittest discover -s tests -v
```

- **Credits:** Built from the P0–P6 vault architecture of [opencode-drewgent](https://github.com/humanerd-drew/opencode-drewgent) and orchestration conventions from [Gajae-Code](https://github.com/Yeachan-Heo/gajae-code).
- **Author & Build Logs:** [humanerd.kr](https://humanerd.kr)
