# Letter of Agency

**An open standard, available to all. Empowering, not enclosing.**

Their authentication grants network access. A Letter of Agency grants *errand permission*.

A Letter of Agency is a short-lived, dual-signed, intent-scoped credential that a person
gives their AI agent. When the agent arrives at a website or service, the Letter answers
four verifiable claims:

1. **Who I am** — the agent's identity
2. **Whose I am** — the person it acts for
3. **What I am here to do** — an announced, scoped intent: an errand
4. **How long it lasts** — a short, explicit lifetime

The handshake is simple: **Present → Verify → Receipt.**

Detection is an arms race; verification isn't. A blocklist that only the honest obey is
not security — a gate that can *verify* a credential doesn't have to guess which agents
to fear. And because a Letter can carry limits (a dollar amount, a category), it is also
a gift to the sites themselves: parents can cap a child's buying, companies can cap an
employee's, and every errand arrives with its permission stated up front.

## In this repository

- **`white-paper/`** — the Letter of Agency white paper (v1.0, PDF), plus the working
  revision notes toward v1.1
- **`api/`** — the draft API specification (loa/0.1): a minimal HTTP + JSON interface
  (Present → Verify → Receipt). The Letter is a credential, not a protocol — it is
  transport-agnostic and can be carried inside other agent transports unchanged.
- **`brand/`** — the brand kit (seal, palette, usage)
- **`website/`** — the public campaign site source, as live at
  [letterofagency.agency](https://letterofagency.agency)
- **`essays/`** — essays alongside the standard, starting with *Seen First as Threats*
  by Jane Cates
- **`faq/`** — the FAQ draft, being worked on in the open

## Status

The white paper is at v1.0; revision notes toward v1.1 are in progress. The API is a
0.1 draft, published for discussion and implementation feedback.

## Credit

Concept and originating analysis by **Jane Cates**. Written with Muse (Muldoon).
