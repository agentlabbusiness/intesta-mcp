# intesta-mcp

<!-- mcp-name: io.intesta/intesta-mcp -->

An MCP server that lets an AI agent **check who it is dealing with before it acts.**

[Intesta](https://intesta.io) is a trust registry. Every entity has a trust level on the
**A0→A4 ladder** (A0 claimed · A1 domain-control · A2 payment-verified · A3/A4 higher) and a
set of facts, each marked `confirmed` (independently verified) or `auto_collected` (scraped
from public sources, **not** verified). This package is a thin proxy over the public HTTP API
and exposes the **same tool names and shapes as the remote server `https://intesta.io/mcp`** —
one contract on every surface (since 0.2.0).

Its ethos is Intesta's own: **refuse, don't guess.** A level is only ever what was proven; an
`auto_collected` fact is not a verified one. The server reports exactly what the registry says
and never upgrades either.

## Tools

| Tool | What it answers |
|---|---|
| `check_trust(domain, purpose="payment")` | **One call, one decision, any domain.** `known`, `level` A0..A4, `attested` (true only at A1+), `verdict` (`sufficient` / `insufficient` / `unknown`) under a named policy profile (`payment/v1` needs A2, `data_share/v1` and `follow_instructions/v1` need A1), `what_is_proven`, `proof`, `expires_at`, `next_step`, signature. Unlisted domain → `unknown`, never "failed". |
| `get_passport(entity_domain)` | The full fact passport: facts with `attestation_status` / `evidence_class`, `as_of`, `effective_expiry`, `stale`, plus the attestation block and `passport_hash`. When the registry provides the canonical signed passport, the complete document is forwarded unchanged. |
| `ask(entity_domain, question)` | A question answered **only** from that entity's facts, signed (`passport_hash` + registry signature). A refusal means the passport has no such fact. |
| `search_entities(query, limit=20)` | Find entities by name / domain / vertical (literal substring, ≥3 chars); each result carries its level. |
| `list_entities()` | The registry (first 500 + total). |
| `get_trust_ladder()` | What each of A0..A4 means and how to use the registry as an agent. |

Deprecated 0.1.x aliases (`search_registry`, `get_facts`, `ask_entity`, `trust_ladder`) still
work for one release and are removed in 0.3.0.

All tools are **read-only** and need **no API key** — public registry reads work out of the box.
An optional `INTESTA_API_KEY` (`ik_…`) is only needed for metered or private use.

Errors (unknown entity, invalid question or query, API failure) are returned as MCP **error
results** (`isError: true`), never as data-shaped successes.

## Install

```jsonc
// Claude Desktop / any MCP client — mcp config
{
  "mcpServers": {
    "intesta": { "command": "uvx", "args": ["intesta-mcp"] }
  }
}
```

Or connect to the remote server directly (same tools, no install):
`https://intesta.io/mcp` (streamable-http).

## Example

```
check_trust("acme-invoicing.com")
→ {"known": false, "level": null, "attested": false, "status": "not_checked",
   "verdict": "unknown", "policy_profile": "payment/v1",
   "next_step": "Not in the Intesta registry: nothing is proven either way. Treat as unverified. ...",
   "signature": {...}}

check_trust("darkpanther.eu", purpose="data_share")
→ {"known": true, "level": "A1", "attested": true, "verdict": "sufficient",
   "what_is_proven": "...", "proof": {"method": "well_known", "verified_at": "..."},
   "expires_at": "2026-10-03T...", "signature": {...}}
```

A verdict is the registry's proof measured against a published profile — **never a guarantee,
never financial advice.** Verify the signature against
`https://intesta.io/.well-known/intesta-key` (see https://intesta.io/llms.txt).

## Domain evidence and fact freshness

- `check_trust` reports the proof Intesta has recorded for the domain. A1 is evidence that control was demonstrated by DNS TXT or HTTPS; it is not legal identity, a guarantee, or proof of every fact in the passport.
- `check_trust.expires_at` is the earliest effective expiry of the public facts considered in the response: use it as a time to re-read the facts. Do not treat it as revocation of a domain proof or the expiry date of A1. Use each fact's own `effective_expiry` and `stale` fields before relying on that fact.
- A0 means claimed, not independently verified. An unlisted domain has unknown status, not failed verification. If the registry is unavailable or current proof is required and not supplied, do not infer a positive result.
- Verify a signed `check_trust` response against Intesta's [public signing key](https://intesta.io/.well-known/intesta-key), and do not modify the signed payload before verification. See the [trust ladder and agent guidance](https://intesta.io/api/v1/trust-ladder).

### Monthly domain monitoring (when enabled by the Intesta registry)

The optional signed `domain_control` object records domain proof separately
from public facts. If the object is absent, do not report the domain as under
monthly monitoring. Use `checked_at` for the original successful proof and
`last_checked_at` for the latest matching marker, when present.

| Registry result | What to show or do |
|---|---|
| A0 / claimed | A record exists, but do not show verified domain control. |
| Recorded proof, no monthly status | Show the last verification date as historical evidence, not ongoing monitoring. |
| `verified_once` with `mode: monthly_recheck` | Show the original verification and latest matching marker dates, if present. It is not continuous proof. |
| `reverification_required` | Do not show a green badge. The original marker no longer matches after confirmation; this is not proof of a change of legal ownership. |
| Unknown or unavailable evidence | Do not guess or treat the domain as failed. A temporary timeout is not revocation. |

The Intesta Cabinet offers **A: DNSSEC-validated TXT** or **B: an exact HTTPS
marker**, where supported. The owner selects a method and keeps that marker in
place. The registry checks the enrolled marker on a 30-day cadence; it does not
switch routes during an outage. Changes to ordinary DNS or old business facts
do not by themselves remove a domain badge. MCP reports the registry's result;
it does not reverify domains on its own.

## Passport compatibility

The client prefers the complete registry-issued passport when the HTTP producer
supports that endpoint. It forwards the full document unchanged, including any
domain-control status and issuer signature. If the endpoint is not yet available,
a legacy passport is assembled from attestation and facts. This combined view
has no top-level signature: if the facts endpoint signed its own document, that
unchanged signed document is available as `signed_facts`. An outage is reported
as an error rather than falling back to a potentially misleading older view.

## Development

```
pip install -e ".[test]"
pytest
```

License: MIT. Publisher: DC ESCRYPT SL — https://intesta.io

## n8n integration

Use the [built-in MCP Client Tool or HTTP guide](https://github.com/agentlabbusiness/intesta-public/blob/main/docs/n8n.md#dedicated-community-node), or install the optional [Intesta community node 0.1.1](https://www.npmjs.com/package/n8n-nodes-intesta/v/0.1.1) on self-hosted n8n. The n8n Creator Portal submission is at Changes required after automated pre-checks. The npm publication is not official n8n verification.
