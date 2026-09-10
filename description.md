# Project Description

## The short version

A skill for drafting and auditing Cookie Policies, Privacy Policies, and Cookies & Similar
Technologies notices, built by reading the actual current PECR/UK GDPR/DUAA 2025 position rather than
working from training-data memory of what GDPR used to require, and by fetching real, live policy
pages from eBay, Etsy, Vinted, WooCommerce, and Mailchimp rather than assuming a generic e-commerce
template covers all of them. v1.0.0 — first build, seven modules, one shared link register.

## The problem

Two unrelated failure modes get bundled together whenever "write me a privacy policy" gets handed to
an AI system. The legal failure: the output is generic boilerplate that doesn't match what the site
actually does, or cites a legal position that has since changed — UK cookie law changed substantially
between February and June 2026 under the Data (Use and Access) Act 2025, and a policy drafted from an
older baseline will misstate both the current consent exemptions and the current fine ceiling
(£17.5m/4% of turnover, up from £500,000). The editorial failure: the document contradicts itself,
leaves template fields blank, or drifts between "I" and "we" because nobody read it end to end before
publishing — a pattern found repeatedly in real, live seller policies checked during this build, and
present in both of the case-study documents this skill was built against. A generic humanising pass
doesn't fix the legal problem, and a legal-accuracy check doesn't catch a blank address field. They
need to be checked separately, in that order, because a legally sound draft can still fail on
read-through, and a beautifully-written draft can still misstate the law.

## The approach

One shared legal-baseline module every other module assumes is already loaded, six site-type modules
covering the situations that actually recur across small and mid-sized UK sites, and a seventh module
that does nothing but audit the finished draft against a checklist of real, evidenced defect patterns
— not invented failure modes, but things actually found in live published policies during research:
pronoun inconsistency signalling unedited template text, references to the EU–US Privacy Shield years
after its 2020 invalidation, special-category health data folded into an ordinary "legitimate
interests" paragraph instead of getting its own Article 9 basis, retention periods asserted as a round
number with no stated reason. A shared, dated link register (`references/verified-links.md`) holds
every external URL the modules point to, each one fetched and confirmed live rather than
pattern-matched from a similar service's URL structure — the research for this build found real
near-misses (`ebay.co.uk/help/.../member-behaviour-policies/...` versus the US-spelling
`member-behavior-policies` variant, both of which resolve) that a guessed URL could easily land on
wrong.

## Architecture

```text
SKILL.md                                    — router; the only file with triggering frontmatter
├── uk-eu-legal-baseline/SUBSKILL.md         — PECR, UK GDPR, DUAA 2025, EU GDPR overlap
├── marketplace-linked-sellers/SUBSKILL.md   — eBay, Etsy, Vinted
├── self-hosted-ecommerce/SUBSKILL.md        — WooCommerce / WordPress
├── mailing-list-and-marketing/SUBSKILL.md   — Mailchimp and similar ESPs, CAN-SPAM
├── content-and-blog-sites/SUBSKILL.md       — Analytics, AdSense, comments, embeds
├── membership-and-hybrid-venue-sites/SUBSKILL.md — physical-premises data channels
├── writing-register-and-defect-audit/SUBSKILL.md — register rules + real defect checklist
└── references/verified-links.md             — shared, dated external-link register
```

## Design decisions

**Legal-baseline-first, not site-type-first.** Every site-type module explicitly states it assumes
`uk-eu-legal-baseline` was read first and doesn't restate PECR or UK GDPR basics — mirroring the
`writing-legal`/`writing-general` base-plus-additional pattern already used elsewhere in this
repository, rather than duplicating the same legal content seven times and letting copies drift out
of sync with each other as the law changes.

**The link register is dated on purpose, and says so.** A privacy policy skill that links to
platform help pages has a shelf life problem no amount of good drafting solves — those URLs change
without notice. Rather than pretending the link list is permanent, `verified-links.md` states its
verification date up front and tells the reader explicitly to re-check anything older than about six
months, with a worked example of exactly the kind of near-miss URL a guess could produce.

**The defect-audit module is evidence-based, not invented.** Every pattern in
`writing-register-and-defect-audit/SUBSKILL.md` was either observed directly in a live published
policy during this build's research, or in one of the two case-study documents supplied to build it —
kept at the pattern level, not reproduced verbatim, in line with normal practice around reviewing
someone else's document. This is deliberately narrower than a generic "AI writing tells" checklist:
`no-ai-slop` already states that legal and compliance documents are exempt from its own humanisation
rules, so importing that skill's pattern library wholesale would have meant flagging correct legal
register as a defect. The checklist here only catches things that are actually wrong, not things that
merely read as formal.

**Register rules are extracted, not inherited wholesale.** `professional-technical-writing`'s clarity
principles (who-does-what attribution, one term per concept, cutting padding) apply here because they
sharpen legal precision rather than fighting it. Its broader house style doesn't get imported
uncritically — a privacy policy isn't a user manual, and the two document types diverge exactly where
`writing-register-and-defect-audit/SUBSKILL.md` says they do.

## Trust and boundaries

The non-negotiable ground rule in `SKILL.md` — never invent a fact about the business being drafted
for, and never invent a plausible-looking URL — exists because the DUAA's raised penalty ceiling
means a confidently wrong policy is now a materially worse outcome than an honestly incomplete one
with clearly marked placeholders. This skill states plainly, in its own `SKILL.md`, that it is not a
substitute for a qualified data protection solicitor's sign-off on anything processing special
category data at scale, operating outside the UK/EU, or facing an active regulatory enquiry.

## Current state

v1.0.0, built and verified in a single session on 9 September 2026. All seven modules are complete
prose, not stubs. The link register holds entries fetched live in that session; none are
pattern-matched or carried over from training-data memory of what these platforms' URLs used to be.

## Limitations and awkward bits

The DUAA 2025 rollout was still active at build time — the statistical-purposes exemption and the
complaints-procedure duty are the two areas most likely to have sharpened ICO guidance by the time
this is read, and `uk-eu-legal-baseline/SUBSKILL.md` says so rather than presenting itself as a fixed,
permanent statement of the law. No eval suite exists yet for this skill's actual drafting output —
only the defect-audit checklist, which is a manual review aid, not an automated test. Vinted's URL
structure was the least stable of the three marketplaces checked and `verified-links.md` flags this
rather than asserting confidence it doesn't have.

## Future direction

An eval suite comparing this skill's drafted output against a set of known-good and known-defective
sample policies would be the natural next addition, parallel to the manual defect-audit checklist that
exists now. A standing reminder to re-verify `references/verified-links.md` on a schedule — rather
than only when a task happens to need a link that turns out to be dead — would close the same class of
drift risk this repository's other skills have already found in their own bundled tooling.
