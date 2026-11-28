# Letter of Agency API — loa/0.1

**Status: EXPERIMENTAL — a first try, for discussion. Not a standard, not stable, expect breaking changes.**
**DRAFT — prepared Sat Nov 14, 2026, overnight, for Jane Cates to approve/edit. Nothing published.**

Concept: Jane Cates, "The Letter of Agency: Verifiable Delegation for Personal AI Agents" (white paper, Nov 13, 2026).

## 1. What this is

A minimal HTTP API by which:

- an **agent** presents a **Letter of Agency** to a **verifier** (a site/service — e-commerce first),
- the verifier checks it and issues a narrow, one-errand grant — or a plain refusal,
- the actions taken are receipted back against the Letter, auditable by the **principal (durable owner)**,
- and the principal can revoke at any time.

It implements the white paper's **Present – Verify – Receipt** protocol. Trust attaches to the accountable owner and the chain of delegation — never to a session, cookie, or browser fingerprint.

## 2. The Letter

A Letter is a JSON object carrying the paper's **four verifiable claims**:

| Claim | Field(s) |
|---|---|
| Who I am (agent identity) | `agent`, signed by the agent's platform (`iss`) |
| Whose I am (delegation) | `principal`, `delegation` (principal's signature over agent + intent + audience + expiry) |
| What I am here to do (intent) | `intent` — plain language **and** machine-readable scopes, plus `limits` |
| How long it lasts (validity) | `iat`, `exp`, `aud` (audience binding), `jti` (unique Letter ID) |

Dual-signed: once by the agent platform (agent identity), once by the principal (delegation). A forged or altered Letter fails verification.

### Illustrative example Letter — ILLUSTRATIVE ONLY, not a normative schema

Consistent with the white paper's Appendix A, expanded only for readability:

```json
{
  "loa": "0.1",
  "iss": "agent-platform.example",
  "agent": "agent:muldoon-0533",
  "principal": "principal:pseudonymous-id-7f3a",
  "delegation": "sig(principal, agent + intent + aud + exp)",
  "intent": {
    "plain_language": "Check the status of one order",
    "scopes": ["order_status"]
  },
  "limits": { "purchase": false, "account_changes": false },
  "aud": "verifier.example",
  "iat": "2026-11-13T17:00:00-05:00",
  "exp": "2026-11-13T18:00:00-05:00",
  "jti": "letter-2026-11-13-0001",
  "signature": "sig(agent-platform, letter)"
}
```

Notes:

- `principal` is a pseudonymous-but-accountable identifier — resolvable by the issuing platform under due process, so a Letter does not broadcast the owner's legal identity to every site (white paper §6).
- Expiry in this example is 1 hour; minutes-to-hours is the intended range. A Letter is for **one errand**, not a standing pass.

## 3. Discovery

A verifier that accepts Letters publishes:

`GET /.well-known/letter-of-agency`

```json
{
  "loa_versions": ["0.1"],
  "intents_supported": ["order_status", "account_lookup"],
  "present_endpoint": "https://verifier.example/loa/0.1/present",
  "receipts_endpoint": "https://verifier.example/loa/0.1/receipts",
  "revocation_endpoint": "https://verifier.example/loa/0.1/revoke",
  "agent_platform_keys": "https://verifier.example/loa/0.1/jwks-or-trusted-issuers",
  "max_letter_lifetime_minutes": 120
}
```

No endpoint at that path = the site does not accept Letters (yet). Agents must not present Letters to sites that have not opted in.

## 4. Present

`POST /loa/0.1/present` — the agent presents its Letter **before acting**, in the open, not disguised as a browser.

Request body: the Letter JSON (§2), over TLS.

## 5. Verify

On receiving a Letter, the verifier checks, in order:

1. **Signatures** — platform signature valid for the agent claim; principal signature valid for the delegation claim (keys discovered via the issuer's well-known endpoint / registry — see Open Questions).
2. **Audience** — `aud` names *this* verifier. A Letter for another site is refused.
3. **Expiry** — `exp` not passed; lifetime within the verifier's stated maximum.
4. **Replay** — `jti` not seen before (verifier records `jti` until `exp`; see §8).
5. **Revocation** — the Letter / delegation is not on the revocation status the verifier checks.
6. **Scope** — the requested action falls **inside** `intent.scopes` and `limits`. Anything outside is refused, not partially trusted.

### Grant (success)

A narrow, one-errand grant, bound to the Letter:

```json
{
  "grant": "grant-token-opaque",
  "letter_id": "letter-2026-11-13-0001",
  "scopes_granted": ["order_status"],
  "expires_at": "2026-11-13T18:00:00-05:00"
}
```

- The grant inherits the Letter's expiry or is shorter — never longer.
- The grant authorises only the granted scopes, only at this verifier.
- The agent then makes its ordinary API calls for that errand, presenting the grant — it does not crawl, browse, or improvise outside the errand.

### Refusal (failure) — plain, machine-readable, final for that Letter

```json
{ "error": "scope_exceeded", "letter_id": "letter-2026-11-13-0001" }
```

Error values for v0.1: `signature_invalid`, `audience_mismatch`, `letter_expired`, `letter_replayed`, `letter_revoked`, `intent_not_supported`, `scope_exceeded`.

A refusal is not an invitation to retry disguised as a human or a browser. The agent reports the refusal to its principal.

## 6. Receipt

Every action taken under a grant is logged against the Letter ID.

`POST /loa/0.1/receipts` (verifier → agent platform / principal's audit log), and the principal can read receipts for their Letters:

```json
{
  "letter_id": "letter-2026-11-13-0001",
  "action": "order_status",
  "detail": "Order status read: shipped",
  "at": "2026-11-13T17:12:04-05:00",
  "verifier": "verifier.example"
}
```

The principal's view, in the paper's words: *"Your agent, acting under Letter #…, did X at time T."*

## 7. Revoke

`POST /loa/0.1/revoke` — by the principal (via their platform), naming a `letter_id` or the whole delegation.

- Revocation voids the Letter and any live grant under it.
- Verifiers check revocation status at Verify time (§5, step 5). How fast revocation propagates is an open question (§9) — short Letter lifetimes are the v0.1 safety net.
- An agent that acts outside its declared intent **voids its own Letter** — verifiers should treat out-of-scope action as grounds to revoke the grant and report the agent's platform.

## 8. Intent vocabulary — v0.1 (read-only only)

Start deliberately tiny. Expressiveness is worthless if scopes go so broad they mean nothing (paper §9).

| Intent | Meaning | Limits |
|---|---|---|
| `order_status` | Read the status of **one named order** belonging to the principal | Read-only; order identified in the request, not enumerated |
| `account_lookup` | Read basic account facts the principal could see themselves (e.g. account standing, saved addresses on file) | Read-only; no changes, no credential or payment-instrument details |
| `order_history_summary` | Read a summary list of the principal's recent orders | Read-only; summary fields only |

That's the whole v0.1 vocabulary. New intents arrive by versioning the vocabulary, not by stretching these.

## 9. Non-goals for v0.1 (explicit)

- **No payments, no purchases** — no scope in v0.1 can move money (the paper's specimen Letter has `purchase: false`; purchase intents with price ceilings are a later version's problem)
- **No account changes** — no edits, no settings, no address changes
- **No messaging or posting** on the principal's behalf
- **No open-ended access** — no "browse my account", no general browsing/scraping permissions, no standing grants
- **No cross-site reuse** — one Letter, one audience, one errand
- **No human impersonation** — Letters exist precisely so agents stop disguising themselves as browsers

## 10. Security notes

- **Replay:** `jti` is unique per Letter; verifiers store seen `jti`s until the Letter's `exp` and refuse repeats. Grants are single-errand and short-lived.
- **Expiry:** minutes to hours, single-purpose. A stolen Letter is useless outside its audience and its window (audience binding + short life are the mitigation, per paper §6).
- **Audience binding:** `aud` is checked before any scope is honoured — a Letter captured at one site cannot be replayed at another.
- **Forged Letters:** dual signatures; verification uses the issuer platform's published keys and the principal's account attestation. A broken chain = refusal.
- **Confused principals:** the signing flow must show the intent in plain language at signing time; v0.1's read-only vocabulary keeps the blast radius of a tricked signature small.
- **Transport:** TLS everywhere; Letters and grants are bearer-sensitive — never log full Letters at the verifier beyond the `jti` + receipt record.
- **Privacy:** pseudonymous principal identifiers by default (§2); accountability is resolvable through the issuing platform, not broadcast.

## 11. Open questions (inherited from the paper, §9, plus API-specific)

- **Key discovery & governance:** how do verifiers discover and trust agent-platform keys at web scale without a single gatekeeper? Who operates any registry?
- **Who governs this vocabulary** — and the standard itself (IETF/W3C-style open process is the paper's ask)?
- **Principal signing UX:** how does a non-technical owner sign a Letter legibly and safely, on a phone, without training themselves to click through?
- **Revocation propagation:** how quickly must a revocation take effect at verifiers to be meaningful?
- **Liability:** when an agent acts *within* its Letter but against the principal's true wishes, who bears it? A Letter proves delegation, not wisdom.
- **Grant transport:** header vs body for presenting the grant on subsequent API calls — left unspecified in 0.1 on purpose; real implementations should pick one and say so in their discovery document.

---

*loa/0.1 EXPERIMENTAL. Comments and breakage reports welcome — that is what a first try is for.*

---

## Proposed extension (Jane, Nov 14, 2026): edge/DNS-provider integration — the third policy option

> **Status: PROPOSED EXTENSION — beyond loa/0.1, NOT part of the v0.1 core.** Recorded the morning of Nov 14, 2026, after Jane found Cloudflare's personal-agent control panel (see the evidence section in `distribution-strategy.md`). Nothing in §§1–11 changes; this is a direction for a later version, not a v0.1 requirement.

### The idea

Infrastructure/edge providers (DNS/CDN — Cloudflare is the observed example) already sit at the exact layer where agent requests are allowed or blocked, and they already offer site owners a per-agent policy switch. Today that switch is binary: **Allow** or **Block** by vendor brand. The extension adds a third position:

| Policy | Meaning |
|---|---|
| **Allow** | Agent class admitted as today, no Letter required |
| **Block** | Agent class refused, as today |
| **Letter-required** | Agent class admitted **only** when the request carries a valid Letter of Agency that verifies — "accepts only with a proper authenticated Letter of Agency" |

### How it maps onto Present–Verify–Receipt

The flow is the same one this draft already specifies; only the verifier moves to the edge:

1. **Present** — the agent presents its Letter *with* the request (the grant-transport question in §11 applies here at the edge exactly as at an origin).
2. **Verify (at the edge)** — the provider checks the Letter before the request reaches the origin: dual signatures (agent platform + principal), `aud` audience binding, `exp` expiry, intent scope against the site's Letter-required policy, and revocation status. Pass → the request is forwarded to the origin, marked as Letter-verified. Fail → refused at the edge, with a plain coded refusal, and the origin never sees it.
3. **Receipt** — the edge logs the action against the `letter_id`, producing the same owner-auditable receipt as §6 ("Your agent, acting under Letter #…, did X at time T") — one receipt stream covering every site behind that provider, instead of a separate log per site.

### Who does what — the distinction that matters

- **The site owner CHOOSES the policy.** Allow / Block / Letter-required remains the site owner's decision, set per agent class in a panel they already have.
- **The provider ENFORCES it and performs the verification** at the edge. Enforcement moving to the provider does not move the choice.
- **The user (the durable owner) still SIGNS the Letter.** Delegation still originates with the principal; the provider verifies the principal's signature, it does not issue the authority.

### Why this eases adoption — headline reason: audience size

Jane's core point: **there are far fewer DNS/edge providers than there are e-commerce sites, apps, and services.** Providers number in the handful; merchants number in the millions. They are a much smaller target audience — for this campaign, and for adoption generally.

- A handful of providers adopting Letter-required would cover **more sites than persuading merchants one by one** ever could: one edge implementation reaches every site behind that provider, network-wide.
- Site owners then adopt by picking from a dropdown they already use — no code, no integration project.
- Individual e-commerce (and other) developers build **nothing**: no verifier, no key handling, no receipt store.
- The adoption bottleneck shrinks from "every developer, every merchant, one at a time" to "a handful of providers plus an open standard they can each implement once."

### The honest caveat — gatekeeper / centralisation risk

This concentrates a powerful gate in a few very large providers. If Letter verification becomes one vendor's proprietary feature, that vendor effectively decides whose agents may act on much of the web — recreating, at the identity layer, the brand-level blocking problem this proposal exists to fix. The safeguards are the ones the white paper already insists on:

- The Letter format and verification rules must remain an **open, multi-provider standard** (the paper's §9 ask: an IETF/W3C-style open process), implementable by any edge provider, host, or origin.
- **Letter-required must never become the only provider's proprietary option** — a site or agent must always be able to verify Letters without that vendor (origin-side verification per §§1–11 stays fully valid).
- Receipts and revocation must be portable across providers, so switching providers never strands a principal's audit trail.

Jane's own framing of the provider role was "kind of advantageous, **maybe**" — this caveat is the reason for the "maybe," and it stays attached to the proposal wherever the proposal goes.

---

## Landscape note (Nov 14, 2026): existing Cloudflare authentication — network access, not task permission

*Context: while setting up Cloudflare for her own domains, Jane reviewed the authentication offerings Cloudflare currently presents to a site owner (screenshots filed in the evidence folder alongside this paper, Nov 14, 2026: Free-plan security features, Cloudflare Access, Cloudflare Zero Trust, and the Developer Platform pricing pages). This note records what those offerings do — and the layer they do not reach.*

### What exists today falls into two families — both decide reachability by identity

- **Human authentication — Cloudflare Access / Zero Trust.** Access puts a login screen in front of an application and verifies the person before they reach it: login via an identity provider (Okta, Azure AD, Google), multi-factor authentication, and device posture checks on every attempt. It protects web apps, SaaS apps, private network resources, and infrastructure such as SSH, RDP, and databases, with granular, contextual policies. The question it answers: *is this a known, verified person, and may that person reach this app?*
- **Machine authentication — service tokens and mutual TLS.** A service presents a token or a client certificate (for example, Mutual TLS for Workers). The credential stands for the machine or service itself. The question it answers: *is this a known machine, and may that machine reach this resource?*

**Bot Fight Mode** sits on the other side of the same dashboard — signature-based defence that challenges traffic with known bot signatures. It is the blocking mechanism already filed in this project's evidence (the personal-agent allow/block panel): defence by *what the traffic looks like*, not by *who sent it or why*.

### The gap: none of this authenticates delegation

Everything above authenticates an **identity** — a human or a machine — and grants or denies **reach**. None of it carries:

- a **principal's signature** — the durable owner's own authorisation, distinct from the agent's identity;
- an **announced intent** — a stated errand the verifier can check the request against;
- **per-task scope and expiry** — permission for *this* task, ending when the task's window ends, rather than standing access for an identity;
- a **delegation relationship at all** — "this agent acts for this person" is a claim none of these mechanisms can express or verify.

The human-authentication family also assumes an **interactive login ceremony**: a person at a keyboard, completing IdP sign-in and MFA. A personal agent acting on its owner's behalf cannot perform that ceremony — and must not be handed the owner's credentials to fake it, which is precisely the unsafe pattern a Letter of Agency exists to replace. A Letter operates one layer up: *may THIS agent do THIS task for THIS person, now?*

**Jane's summary (Jane Cates, Nov 14, 2026):** in plain-English terms, the existing offerings grant **network access rather than task permission** — and the scheme's own term for what a Letter grants is **errand permission** (see Terminology below). Campaign-ready form: **"Their authentication grants network access. A Letter of Agency grants errand permission."**

### Terminology

- **Errand Permission** — the Letter of Agency scheme's term: a principal's scoped, expiring authorization for an agent to perform one specific, announced task (an errand), as distinct from network access (permission to reach a resource) and from generic task permission. Existing edge authentication grants network access; a Letter of Agency grants — and verifies — errand permission.
- **Task permission** — plain-English gloss for *errand permission* (above); not the scheme's term.

### Forward note — a possible prototype host (unverified)

Cloudflare's own Developer Platform free tier, as shown in the same screenshots — Workers Free ($0, 100,000 requests/day), Mutual TLS for Workers, Workers KV storage, static asset hosting, and 200,000 logs/day — **appears sufficient to prototype a "Letter-required" edge verifier**: a Worker that checks a presented Letter's signatures, audience, expiry, and scope at the edge, with KV holding revocation/receipt state. This is recorded as an unverified possibility to explore, in keeping with the edge-integration extension proposed above — **not** a commitment, and **not** a claim that any such prototype has been built.
