# agent-catalog

An open specification for an origin-level umbrella manifest that lets any website publish a single document describing every agent-facing surface it exposes to LLM agents.

A publisher drops one JSON file at `/.well-known/agent-catalog.json`. That file aggregates pointers to their existing standards — OpenAPI docs, MCP servers, A2A agents, installable skills, SDKs, and ingestable documentation — together with the auth schemes required to use them. One fetch, complete picture.

The format is pointer-first: it references existing standards rather than reinventing them. RFC 9727 for APIs, MCP SEP-1649 for MCP servers, Google A2A for agent endpoints, SKILL.md for installable skills, RFC 8414 for OAuth metadata. The catalog's contribution is the aggregation, per-resource SHA-256 integrity hashes, optional Sigstore signing, token-budget hints for documentation ingestion, deterministic markdown content negotiation, and a two-layer auth vocabulary separating identity from authorization.

## Repositories

| Repo | What it is |
|---|---|
| [spec](https://github.com/agent-catalog/spec) | Normative spec, JSON Schema (draft 2020-12), best practices guide, and conformance test suite |
| [server](https://github.com/agent-catalog/server) | Reference server and CLI (`npx agent-catalog serve / build / verify`) plus separable Web Bot Auth middleware |
| [sdk-typescript](https://github.com/agent-catalog/sdk-typescript) | TypeScript consumer SDK — discovery handshake, validation, skill/MCP/doc helpers, Web Bot Auth request signing |
| [sdk-python](https://github.com/agent-catalog/sdk-python) | Python consumer SDK — same surface as the TypeScript SDK |
| [examples](https://github.com/agent-catalog/examples) | Gold-standard example deployment: runnable MCPs, A2A agent, SKILL.md skills, per-harness walkthroughs |
| [meta-skills](https://github.com/agent-catalog/meta-skills) | Four SKILL.md skills for authoring, migrating, validating, and publishing catalogs |

## Quick start

**Publish a catalog:**
```bash
npx agent-catalog serve --source catalog.yaml
```

**Consume a catalog (TypeScript):**
```ts
import { fetchCatalog } from "@agent-catalog/sdk";
const catalog = await fetchCatalog("https://example.com");
```

**Consume a catalog (Python):**
```python
from agent_catalog import fetch_catalog
catalog = await fetch_catalog("https://example.com")
```

**Author a catalog with a skill:**
```bash
npx skills add vercel-labs/agent-skills --skill 'agent-catalog-*'
```
