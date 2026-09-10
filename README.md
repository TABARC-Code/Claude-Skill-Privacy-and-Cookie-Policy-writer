# Privacy & Cookie Policy Writer

**Author:** TABARC-Code

A router and seven sub-skill modules for drafting and auditing Cookie Policies, Privacy Policies, and
Cookies & Similar Technologies notices — built against the actual current state of UK/EU law rather
than a generic template, and against real, fetched examples from eBay, Etsy, Vinted, WooCommerce, and
Mailchimp rather than assumed defaults.

## What it does

Splits the work two ways that generic AI-drafted policies usually conflate: getting the law right
(PECR, UK GDPR, and the Data (Use and Access) Act 2025 changes that landed through 2026), and getting
the document itself right (internally consistent, no blank template fields, no leftover reference to
a legal mechanism that stopped existing years ago). One shared legal baseline, six site-type modules
covering the situations most small and mid-sized UK sites actually fall into, and a defect-audit
module built from patterns found in real published policies rather than invented failure modes.

## Status

v1.0.0. All seven sub-skill modules are written and the shared link register
(`references/verified-links.md`) was built from sources fetched and confirmed live on 9 September
2026 — see the Current state section below for what that does and doesn't guarantee going forward.

## The system

| Module | Covers |
|---|---|
| `uk-eu-legal-baseline` | PECR, UK GDPR, the DUAA 2025 changes (new consent exemptions, the raised fine ceiling, the incoming complaints-procedure duty), and where EU GDPR still applies in parallel |
| `marketplace-linked-sellers` | Shops trading through eBay, Etsy, or Vinted, and what a seller's own supplementary policy should and shouldn't claim |
| `self-hosted-ecommerce` | WooCommerce/WordPress-specific cookie categorisation and the WordPress core placeholder-text trap |
| `mailing-list-and-marketing` | Mailchimp and similar ESPs, PECR direct-marketing rules, the soft opt-in, and CAN-SPAM for US-directed sends |
| `content-and-blog-sites` | Google Analytics/AdSense disclosures, comment cookies, embedded third-party content |
| `membership-and-hybrid-venue-sites` | Sites with a physical-premises component — special category data, payment processor accuracy, event photography consent, safeguarding records |
| `writing-register-and-defect-audit` | Drafting register (why humanising edits don't apply here) plus a checklist of real, evidenced defect patterns |

None of the seven are independently installable — see `description.md` for why the router-only
structure matters here specifically.

## How it works

```text
uk-eu-legal-baseline               — always read first; the shared engine
        ↓
site-type module(s)                — read whichever match the site's actual functionality
        ↓
draft
        ↓
writing-register-and-defect-audit  — run against the finished draft before calling it done
```

Most real sites need more than one site-type module — a WooCommerce store running a Mailchimp signup
form and a blog needs three, read in full, not sampled.

## Requirements

Markdown instruction content only. No scripts, no external services. The link register
(`references/verified-links.md`) needs periodic re-verification as URLs age — see Known limitations.

## Setup

Place the repository wherever Claude's skill discovery looks for user skills.

## Usage

Start every task by reading `uk-eu-legal-baseline/SUBSKILL.md`, then the site-type module(s) matching
the actual site, then draft, then run the defect-audit module against the finished draft. Full
sequence in `SKILL.md`'s Operating sequence section.

## Known limitations

The DUAA 2025 changes were still being phased in through 2026 at the time this was built — the
statistical-purposes exemption and the complaints-procedure duty in particular are areas where ICO
guidance was still being finalised, and the exact conditions may sharpen after this skill's build
date. Re-check `uk-eu-legal-baseline/SUBSKILL.md` against the live ICO guidance before relying on it
if meaningful time has passed. The link register is dated for the same reason — a URL confirmed live
on 9 September 2026 is not guaranteed live indefinitely, and eBay/Etsy/Vinted/WooCommerce/Mailchimp
all restructure their help-centre URLs from time to time. This skill produces drafting assistance, not
legal sign-off — see the "Not legal advice" section of `SKILL.md`.

## Licence

MIT — repository convention; no `LICENSE` file is bundled in this package.
