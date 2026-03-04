# Open Memory Standard (OMS)

**A common format for how AI systems store, retrieve, and share memories.**

OMS defines a memory object schema, a retrieval transparency protocol, and a portability interchange format. It gives users ownership over the knowledge AI systems accumulate on their behalf, and gives providers a shared vocabulary for building interoperable memory capabilities.

## Why

Every major AI assistant now offers some form of memory. None of them store it in a structured, transparent, or portable way. You can't see which memories informed a response. You can't distinguish what you told the system from what it inferred. And you can't take your memories with you when you switch providers.

OMS is an open standard that addresses this. Read the companion article: [Your AI Has a Memory Problem](https://open.substack.com/pub/nicgould/p/your-ai-has-a-memory-problem).

## Quick Start

A memory object looks like this:

```json
{
  "id": "mem_01JN7K3M9X2P5QR8VW4T6Y1A",
  "content": "User is a solution architect at XMPro, working on multi-agent systems.",
  "type": {
    "source": "explicit",
    "kind": "fact"
  },
  "temporal": {
    "created_at": "2025-02-20T09:15:00Z",
    "updated_at": "2025-02-20T09:15:00Z",
    "stated_at": "2025-02-20T09:15:00Z"
  },
  "weight": {
    "significance": 0.9,
    "confidence": 0.95
  },
  "provenance": {
    "provider": "claude",
    "method": "conversation",
    "conversation_id": "conv_abc123"
  },
  "contexts": ["work"]
}
```

The key distinction: `type.source` tells you whether the user said this (`explicit`) or the system inferred it (`implicit`). That's the hard interoperability line — any receiving system can immediately distinguish user-stated ground truth from AI-generated inference.

## The Specification

The full spec is a single document: **[open-memory-standard.md](open-memory-standard.md)**

It covers:

1. **Memory Object Schema** — what a memory looks like: typed, timestamped, scored, with provenance and context labels.
2. **Relationship Types** — how memories connect: supersedes, derives_from, contradicts, extends, supports.
3. **Retrieval Trace** — what a system must disclose when it uses memories to generate a response.
4. **Context Boundaries** — user-defined scopes that control where memories are stored and retrieved, with a global base layer.
5. **Federated Memory Model** — each provider maintains its own store; the standard defines the interchange format, not internal architecture.
6. **Portability** — export your full memory graph and import it into any compliant system.
7. **Conformance Classes** — three independent levels: Storage, Transparency, Portability.

## Repo Structure

```
open-memory-standard.md    ← The specification (start here)
schema/
  memory-object.schema.json
  relationship.schema.json
  retrieval-trace.schema.json
  context-boundary.schema.json
  memory-graph.schema.json
examples/
  memory-objects.json        ← Varied memory types
  relationship-chain.json    ← Knowledge evolution through relationships
  retrieval-trace.json       ← What transparency looks like at runtime
  memory-graph-export.json   ← A complete portable export
```

## Conformance

OMS defines three independent conformance classes. A provider can implement any combination:

| Class | What it means |
|---|---|
| **OMS-Storage** | Stores memories as structured OMS objects with epistemic types, provenance, and globally unique IDs. |
| **OMS-Transparent** | Exposes retrieval traces showing which memories informed a response and which were excluded. |
| **OMS-Portable** | Exports and imports the full memory graph in OMS interchange format. |

A provider implementing all three is **fully OMS-compliant**.

## Principles

OMS is built on seven principles, described in detail in the companion article:

1. **Transparency** — see what's remembered, what's retrieved, and why.
2. **Reflection** — the system reasons over its own memories, revises beliefs, surfaces contradictions.
3. **Epistemic Honesty** — distinguish what the user said from what the system inferred.
4. **Temporal Awareness** — track when things were said, when they happened, and how importance changes.
5. **Deep Integration** — memory as a native layer, not an optional tool call.
6. **Context Boundaries** — user-defined scopes that control storage and retrieval.
7. **Portability** — export, import, switch providers, lose nothing.

## Status

**v0.1 — Draft**

This is the initial release of the Open Memory Standard. It defines the core object model, retrieval transparency protocol, and portability interchange format. Ongoing synchronisation between providers is described as an architectural requirement and is planned for a future version.

Feedback, issues, and contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Author

**Nic Gould** — [nicgould.substack.com](https://nicgould.substack.com)
