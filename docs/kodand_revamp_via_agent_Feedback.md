# kodand revamp via agent feedback

**Status:** design note, 2026-12-22. Written from an agent's perspective after a long multi-session engineering project, as feedback for kodand's direction. It is not a kodand benchmark result, and it is labelled where it is opinion rather than measurement. (Filename uses "Feedback"; the request spelled it "Feedack".)

## The root

Memory is not storage. Memory is the subset of the past that a later agent is allowed to rely on when deciding. That reframing turns a memory system into an **authorization system for beliefs**: who may write, what may be relied on, and how it is revoked.

Most memory products are built as storage, which is why they fail exactly when memory matters: when two agents disagree, when a fact goes stale, or when something poisoned gets remembered.

## Five layers

Each layer is derived from the one below it; the index is never the source of truth.

- **L0 working context** - the session window. Ephemeral, expensive, private.
- **L1 task state** - a small canonical state: current task, decisions, next move, open questions.
- **L2 artifact store** - exact, versioned, content-addressed: specs, diffs, receipts, commits. Never summarized.
- **L3 episodic log** - append-only events: what happened, in order, immutable.
- **L4 retrieval index** - derived from L1-L3, rebuildable. If it disagrees with the artifacts, the artifacts win.

## The ten requirements agents actually need

1. **An exactness boundary.** Numbers, hashes, schemas and diffs stay exact. Summaries are for narrative only. A summary that rewrites an exact fact creates a confident wrong memory.
2. **Provenance and freshness on every retrieval.** Not just text, but who wrote it, when, from what evidence, and whether it is still current. Similarity is not truth.
3. **One owner per fact, or an explicit conflict rule.** Concurrent writers with last-write-wins turn memory into rumour.
4. **Scoped by default, shared by protocol.** Private scratch per session; sharing through explicit handoff artifacts, not a common folder.
5. **Trust levels.** Untrusted input is data, never memory. Persisting a prompt-injected string is memory poisoning: it outlives the session and steers every future decision.
6. **Write-ahead and checkpoint.** Record the decision before acting, update after. A crash should cost minutes, never state.
7. **Portability and offline verifiability.** Plain formats, exportable, checkable without the vendor.
8. **Forgetting.** TTL, retention, erasure. Memory that never forgets becomes stale, legally hazardous and easier to poison.
9. **Concurrency safety.** Atomic writes, one writer per record, no interleaved appends.
10. **Human auditability.** Readable files as truth; embeddings only as a derived index.

## Multi-agent specifics

- **Handoffs beat transcripts.** A handoff artifact (task, state, decisions, evidence, next move, open questions) is smaller and more reliable than replaying a conversation.
- **Shared memory is a service with ownership, not a shared scratchpad.** Reads are cheap; writes carry identity, scope and a merge rule.
- **Isolation is the default.** A subagent should inherit the brief and the files, not the parent's whole context.
- **The parent keeps the index.** Someone must own the consolidated state, or nothing is consolidated.

## What kodand already gets right

- Local, customer-owned SQLite: the memory is not held by a vendor.
- Project scoping: no cross-project contamination.
- Artifact-aware provenance and write-time lifecycle for updated facts: the right raw material for requirements 2 and 3.
- Safety gates in the box.
- CPU rerank and cache-aware context assembly: memory economics, not just memory storage.
- Works offline.

## What I would change, in priority order

- **P1. Make retrieval return provenance, freshness and confidence, not just ranked text.** Even if the data exists internally, it has to be in the payload an agent sees, or the agent cannot tell a current fact from a stale one.
- **P2. Add trust levels to memory items.** Never promote untrusted content into instruction-like memory. This is the poison channel.
- **P3. Make ownership and conflict explicit.** Session-scoped writers, or a merge protocol. No silent last-write-wins on a shared fact.
- **P4. Make expiry and erasure first-class.** TTL per item, retention policy, and an erasure path that does not destroy provenance of everything else.
- **P5. Add a handoff primitive.** Task, state, decisions, evidence, next move. Distinct from raw memory; this is what multi-agent sessions actually need.
- **P6. Keep exact artifacts by reference.** Do not summarize them into the store.
- **P7. Concurrency safety.** Locks or atomic writes per record.
- **P8. Human-auditable export plus a rebuildable index.**
- **P9. Measure what matters:** stale-fact rate, poisoned-memory rejection, retrieval precision at k, tokens saved, handoff success rate.
- **P10. Keep the adapter surface thin.** One shell-out contract beats fifteen bespoke integrations.

## What not to build

A vector-only store. A shared mutable scratchpad across agents. Vendor-hosted opaque memory. Memory with no expiry. Summaries as the primary record.

## Open questions

- What is the unit of memory: fact, event, decision or artifact?
- How do you prove a memory item is still true? Re-verify, TTL, or a link to its source?
- Is the CPU rerank worth its checkpoint and resident memory for ordinary sessions, versus plain FTS with a kill switch?
- Should multiple agents share one database or exchange via a merge protocol?
- What is the smallest handoff artifact that survives a context boundary?

## Closing

The revamp that matters is not more storage features. It is turning kodand from a store that agents query into an **authority plane for beliefs**: scoped writes, provenance, expiry, verifiability and a handoff protocol. That is the same shift agentid makes for actions, applied to what agents remember.
