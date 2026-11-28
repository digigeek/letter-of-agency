# Brand kit — Letter of Agency / Campaign for AI Agency

**DRAFT — prepared Sat Nov 14, 2026, for Jane Cates to approve/edit. Nothing in
this file has been published, posted, or applied anywhere. Slogans carry two
provenance tiers: Jane's own words, and Muldoon's wording. The Muldoon-worded
lines (#5–#8) were ADOPTED by Jane on Nov 14, 2026 — adopted lines may be used
freely, but are never presented as Jane's own words.**

Jane asked for this on Sat Nov 14, 2026 (~01:42 ET): "marketing materials
and such maybe snappy logos, some imagery and slogans to make everything
look nice and resonate with people." It was promised as part of the morning
strategy; the distribution strategy and website got the slogan seeds, but no
brand-kit document existed until this one. It closes the "Logo/brand imagery
and final slogan picks" item left open in `letter-of-agency-website/README.txt`.

## 1. Identity

- **Name:** The Letter of Agency
- **Short form:** LoA (for the protocol: `loa/0.1`, experimental)
- **Campaign:** The Campaign for AI Agency
- **Concept credit:** Jane Cates (concept and originating analysis), written with Muse (Muldoon)
- **Domains:** letterof.agency (front door, 308 redirect) → letterofagency.agency (hosted site)

## 2. Logo

### Primary — The Seal (already built, on the website)

**DECIDED (Nov 14, 2026): the seal is the brand mark — seal only, no
monogram.** Jane, on seeing the examples: "Brand mark seal only absolutely
without question. That's so strong." The seal is the strong mark; it is used
everywhere a mark is needed (display, avatar, favicon, lockup).

A sealed envelope inside a double ring, gold on ink — a wax-seal mark for a
letter that proves something. It is already the hero mark in
`letter-of-agency-website/index.html` and is saved as a standalone file at
`../letter-of-agency-website/logo-seal.svg` so it can be reused (site header,
PDF cover, social avatar, GitHub repo).

- Use on paper/cream backgrounds; the gold ring reads at small sizes.
- Do not recolour it, add a drop shadow, or put text inside the ring.

### Lockup — Seal + wordmark

Seal on the left, stacked text on the right:

> **The Letter of Agency**
> *A personal agent is not a swarm.*

Georgia serif for the name (see §4), tagline in italic serif underneath.
This is the lockup for the website hero, the white-paper cover, and the
LinkedIn article header.

### Monogram — proposed and exampled, NOT ADOPTED (rejected Nov 14, 2026)

A single ring with **LoA** in Georgia serif, gold on ink — no envelope, so it
stays legible at 32 px. Suggested SVG (draft, not yet rendered anywhere):

```svg
<svg viewBox="0 0 96 96" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="LoA monogram">
  <circle cx="48" cy="48" r="45" fill="#1b2a3a"/>
  <circle cx="48" cy="48" r="38" fill="none" stroke="#8a6d1f" stroke-width="2"/>
  <text x="48" y="60" text-anchor="middle" font-family="Georgia, serif" font-size="30" fill="#fbf9f5">LoA</text>
</svg>
```

**Status: REJECTED (Nov 14, 2026).** The monogram was proposed and shown to
Jane in side-by-side examples (large, avatar crop, favicon size, header
lockup, light and dark — `letter-of-agency-website/brand-mark-examples.html`)
on Nov 14, 2026. Jane decided seal only, without question — the seal is the
strong mark. This proposal and its example are kept on record as considered
and not adopted; do not use the monogram anywhere.

## 3. Palette — taken from the website, so everything already matches

| Role | Colour | Hex |
|---|---|---|
| Ink (text, dark backgrounds) | deep slate blue | `#1b2a3a` |
| Ink soft (secondary text) | muted slate | `#3c4c5e` |
| Paper (background) | warm cream | `#fbf9f5` |
| Card | white | `#ffffff` |
| Line (borders) | pale parchment | `#ddd5c6` |
| Accent (seal, rules, links) | wax-seal gold | `#8a6d1f` |
| Accent soft (highlight panels) | pale gold wash | `#f3ecd9` |

Rationale, in one line: paper and ink because it is a *letter*; gold because
it is a *seal*. No new colours were introduced for the kit — the site, the
paper, and the posts should all look like the same object.

## 4. Type

- **Headings and taglines:** Georgia, serif (as on the website) — a letter, not a dashboard.
- **Body:** system sans (-apple-system, Segoe UI, Roboto, Helvetica Neue, Arial) — as on the website.
- No webfonts, no licensed fonts: the whole site and kit stay self-contained.

## 5. Slogans

### Adopted — Jane's words, or lines she adopted (use freely, with provenance)

1. **"A personal agent is not a swarm. Not the same beings, at all."**
   Jane, Nov 13, 2026. The campaign's opening line; already the website hero
   tagline. Best use: hero, first LinkedIn post, social cards.
2. **"Their authentication grants network access. A Letter of Agency grants
   errand permission."** Jane's distinction, Nov 14, 2026; "Errand Permission"
   is the scheme's adopted term. Best use: the explanation slide / second post.
3. **"Detection is an arms race; verification isn't."** Adopted campaign maxim,
   Nov 14, 2026 (Jane: "That's a MAXIM."). Best use: pull-quote, v1.1 epigraph.
4. **"A blocklist that only the honest obey is not security."** Adopted campaign
   line, Nov 14, 2026 (Jane: "that's brilliant I love it"). Best use: the
   rebuttal to "just block them" — posts, talks, v1.1 threat-model section.

### Adopted Nov 14, 2026 — Muldoon's wording, adopted by Jane

Jane adopted all four on Nov 14, 2026 ("adopt"). They may be used freely;
provenance (Muldoon's wording, adopted by Jane) stays attached in this kit.

5. **"They can already name us. They just can't verify us."** From the
   Cloudflare evidence section. **ADOPTED by Jane, Nov 14, 2026.**
6. **"Acting on behalf of — verifiably."** Already on the website's campaign
   section as a closing line; short enough for a badge or footer.
   **ADOPTED by Jane, Nov 14, 2026.**
7. **"Honesty should be the easy path."** Derived from Jane's security
   argument (the toggle punishes the honest). Candidate for a post closer.
   **ADOPTED by Jane, Nov 14, 2026.**
8. **"Prove the errand, not the disguise."** One-line version of
   "detection is an arms race; verification isn't." Candidate for a diagram
   caption. **ADOPTED by Jane, Nov 14, 2026.**

**Rule for all materials:** never present a Muldoon-worded line as Jane's own
words. All eight lines are now adopted; each still carries its date and
provenance in this kit.

## 6. Imagery

- **Architecture diagram (DECIDED Nov 14, 2026: the diagram exists as a graphic
  AND the text flow is kept alongside it;** built as an inline SVG in the
  website v2 draft, spec from the distribution strategy): Owner → Agent →
  Verifier/Merchant, with the Letter presented, verified, and a receipt
  flowing back to the owner. Three steps, labelled Present → Verify →
  Receipt. One image, readable in 10 seconds; it is the diagram the LinkedIn
  article, the GitHub repo, and the canonical page all link to.
- **Personal-agent vs swarm table (from white-paper §5):** a one-image summary
  for sharing — two columns, same facts as the paper, no new claims.
- **Social card (layout spec, 1200 × 630):** paper background, seal top-left,
  slogan #1 in Georgia serif, "letterof.agency" in small caps at the bottom.
  No stock photography of people; the campaign's visual is the seal and the
  words, not a face.
- **What not to use:** franchise names or imagery, generic robot/AI stock art,
  padlocks and shields (the Letter is permission, not a lock).

## 7. Where it applies

- Website hero: seal + slogan #1 (already in place).
- White paper v1.1 cover: seal lockup + slogan #3 or #4 as epigraph (pending Jane's pick at revision time).
- LinkedIn native article + post series: one adopted slogan per post, in order
  #1 → #2 → #3 → #4, matching the series already drafted in the distribution strategy.
- GitHub repo (when created): seal as avatar and on the README, palette
  as above. (Seal only — see §2/§8; the monogram was rejected Nov 14, 2026.)
- Share posts (Threads / X / Facebook): slogan #1 as the opener, as already
  drafted in `share-draft.md`.

## 8. Decisions for Jane

Decided Sat Nov 14, 2026 (Jane, 12:48 ET):

- [x] **Primary hero slogan: KEEP #1** — "A personal agent is not a swarm. Not
  the same beings, at all." stays as the hero. #4 is not swapped in.
- [x] **Brand mark: SEAL ONLY — DECIDED** (Nov 14, 2026, 12:58 ET). Jane
  reviewed the side-by-side examples in
  `letter-of-agency-website/brand-mark-examples.html` and chose the seal,
  "absolutely without question. That's so strong." The LoA monogram option is
  recorded as considered and REJECTED — no monogram; the sealed-envelope seal
  is used at every size, avatars and favicons included.
- [x] **Draft slogans #5–#8: ADOPTED** (Nov 14, 2026) — see §5.
- [x] **Architecture diagram: BOTH** — a graphic (inline SVG) and the text
  flow (Present → Verify → Receipt) are kept together (Nov 14, 2026).
