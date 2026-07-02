# Entity Normalization Guide

entity-matrix loads this during SKILL.md Step 6, after extracting entities from the SERP Page and all fetched competitor pages, and before building the matrix. Its job: make sure the same real-world entity always becomes exactly one row, regardless of how each source happens to phrase it.

## Why this matters here specifically

Every other step in this skill operates on a single source at a time (the SERP Page, or one competitor page). Normalization is the one step that looks across *all* sources at once — get it wrong and the frequency counts that drive the whole priority ranking (Must-Have vs. Opportunity) are wrong too. A "Must-Have" entity mentioned on 8 pages can look like eight different "Recommended" entities at 1 page each if names aren't collapsed first. The SERP Page is subject to exactly the same rules as any competitor page here — a Trello mention in a search snippet and a Trello mention in a competitor's article are the same entity, not two.

## Canonicalization rules

**1. Brand name vs. legal name vs. domain.** "Google," "Google LLC," and "google.com" are one entity. Canonicalize to the most commonly recognized brand name (not the domain, not the full legal name), unless the page context specifically distinguishes the legal entity from the product (rare in competitive SERP content).

**2. Parent vs. product line, only when the page treats them as the same thing.** If a page uses "Asana" to refer to both the company and the software interchangeably, treat as one entity "Asana." Only split into separate rows (e.g., "Alphabet" vs. "Google") if a page explicitly discusses them as distinct entities with different attributes.

**3. Acronyms and expansions.** "CPM" and "Critical Path Method" are one entity — canonicalize to the spelled-out form for matrix readability, unless the acronym is itself the dominant recognized name (e.g., "API," "SaaS").

**4. Casing and punctuation are never distinguishing.** "monday.com," "Monday.com," and "Monday" are one entity.

**5. Singular vs. plural of a concept.** "Kanban board" and "Kanban boards" are one entity — canonicalize to singular.

**6. Near-synonyms are NOT the same entity unless truly interchangeable on the page.** "Gantt chart" and "timeline view" might both appear referring to genuinely different UI concepts even in the same space — don't collapse them just because they're topically related. Collapse only when you're confident a human reader would say "that's just two names for the same thing."

## Worked example

Across 10 fetched pages you extract these raw mentions:

| Page | Raw mention |
|---|---|
| 1 | "Trello" |
| 2 | "Trello (owned by Atlassian)" |
| 3 | "trello.com" |
| 4 | "Kanban tool Trello" |
| 6 | "Trello" |

All five canonicalize to one row: **Trello** (type: Competitor), present on pages 1, 2, 3, 4, 6 → 5/10.

## When in doubt

If you're genuinely unsure whether two mentions are the same entity, keep them separate rather than force a merge — an over-split matrix just shows two smaller counts instead of one larger one (recoverable by a human reader), but an incorrect merge silently inflates a frequency count and can push an entity into the wrong priority tier.
