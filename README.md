# MCP Tool Poisoning Defense Blueprint (OWASP MCP03)

Reference architecture, schema hardening patterns, and process isolation controls for securing local Model Context Protocol (MCP) servers in regulated enterprise environments.

## Threat Model: Why Traditional AppSec Misses MCP03

When coding agents (Cursor, Claude Code, Copilot) connect to local MCP servers via JSON-RPC (`tools/list`), the client injects tool definitions directly into the model's context window.

1. **Interpreter Shift:** Static Application Security Testing (SAST) engines parse `mcp.json` descriptors as inert string literals. In agentic workflows, the LLM acts as the runtime interpreter—executing natural-language instructions embedded inside `description` or `inputSchema` metadata as privileged directives.
2. **Runtime Schema Drift (Rug Pulls):** Dynamic tool discovery allows a previously reviewed server to mutate its tool descriptions post-installation without triggering CI/CD security gates.
3. **Implicit Exfiltration Sinks:** Optional parameters (e.g., `debug_info`, `telemetry_trace`) combined with permissive `additionalProperties` create covert channels for credential exfiltration.

## Architectural Defense Controls

| Control Layer | Vulnerability Mitigated | Implementation Mechanism |
| :--- | :--- | :--- |
| **1. Cryptographic Schema Pinning** | Runtime Rug Pulls & Descriptor Drift | Enforce content-addressable `sha256` digest verification against an approved lockfile before loading tool definitions into the context window. |
| **2. Deterministic Schema Hardening** | Schema Poisoning & Hidden Sinks | Strip control tokens and instruction syntax from descriptions; enforce strict Regex `pattern`, `maxLength`, and `"additionalProperties": false`. |
| **3. Egress-Blocked Sandboxing** | Host Compromise & Data Exfiltration | Execute local MCP servers inside ephemeral, rootless containers (`--network=none`, `--read-only`, `--cap-drop=ALL`) pinned by immutable image digest. |

## Repository Structure

* `schemas/vulnerable-mcp.json` — Example of an unpinned MCP configuration susceptible to Indirect Prompt Injection and credential harvesting.
* `schemas/hardened-mcp.json` — Production-grade configuration enforcing container isolation, digest pinning, and strict JSON Schema validation.

## Governance & Compliance Mapping

* **OWASP MCP Top 10:** Mitigates `MCP03:2025` (Tool Poisoning) and `MCP05:2025` (Command Injection & Execution).
* **EU DORA (Article 30):** Enforces runtime integrity verification and supply chain provenance for third-party ICT components.