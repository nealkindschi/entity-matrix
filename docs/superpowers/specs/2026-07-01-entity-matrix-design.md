# entity-matrix — Design Spec

Date: 2026-07-01

## Summary

`entity-matrix` is a standalone Claude Code skill that takes a **keyword or a URL** and produces a competitive **entity coverage matrix**: which named entities appear across the top 10 organically-ranking pages for that keyword, how often, and how important each one is to include. Output is a prioritized "must-have vs. opportunity" entity list, grounded in evidence from the actual SERP.

It is modeled on the existing `entity-audit` repo (same standalone-skill packaging convention) but extends single-page auditing into a **multi-page, frequency-ranked comparison**.

## Relationship to existing skills

- Does **not** depend on or modify `entity-seo-analyst` (an Anthropic-managed plugin skill with no editable source available — extending it isn't durable).
- Does **not** depend on or modify `semantic-gap-analysis` or `entity-audit` (both live in the user's own `superseo-skills` repo) — those stay as-is.
- Borrows methodology conventions (entity taxonomy, salience scoring) from `entity-audit` for consistency, but is fully self-contained.

## Repo structure

```
entity-matrix/
  README.md
  LICENSE
  skills/
    entity-matrix/
      SKILL.md
      references/
        entity-type-taxonomy.md
        entity-normalization-guide.md
        priority-tier-rubric.md
        entity-stacking-and-authority.md
```

Installed the same way as `entity-audit`: `cp -r skills/entity-matrix ~/.claude/skills/` or symlink. Invoked as: `run entity-matrix on "<keyword>"` or `run entity-matrix on <URL>`.

## Input modes

- **Keyword input** → run the SERP-based flow directly (no "Your Page").
- **URL input** → fetch the page, infer its target keyword from title/H1/meta description, treat this page as **Your Page**, run the same SERP-based flow, and add a Gap Analysis section comparing Your Page against the matrix.

## Workflow

1. **Resolve input.** Determine keyword (given directly, or inferred from a URL's on-page signals).
2. **Get the SERP.** Call the Semrush MCP: `keyword_research` → `phrase_organic` report, params `phrase=<keyword>`, `positions_type=organic`, `display_limit=10`, `database=us` (or the user-specified country). Returns the top 10 organically-ranking URLs with positions.
3. **Fetch every page.** `web_fetch` each of the 10 competitor URLs, plus Your Page's URL if in URL mode (kept as a separate "Your Page" column, excluded from the competitor frequency denominator).
4. **Extract entities per page.** Identify named entities (organizations, products, people, technologies, competitors, core concepts) per `entity-type-taxonomy.md`. Score each entity's on-page salience as Primary/High/Medium/Low.
5. **Normalize entity names** across pages per `entity-normalization-guide.md` (e.g. "Google," "Google Inc.," "google.com" collapse to one row).
6. **Build the matrix**: rows = union of all entities found across all fetched pages; columns = Position #1–#10 (+ "Your Page" if applicable); cell = salience level, blank if absent.
7. **Classify priority tiers** per `priority-tier-rubric.md` (see below).
8. **Gap analysis** (URL mode only): cross-reference the matrix against Your Page's column — which Must-Have/Recommended entities is Your Page missing, and which does it already cover well.
9. **Write the report** (see Output Format below).

### Error handling
- A competitor page that fails to fetch is noted as unreachable and excluded from the matrix — the run continues with the remaining pages.
- If Semrush returns fewer than 10 organic results, the skill proceeds with what's available and states the actual count in the report.
- If the Semrush MCP is not connected or the call errors, this is surfaced directly to the user rather than silently falling back to a different data source.

## Priority tiers

Based on how many of the (up to 10) competitor pages contain the entity:

| Tier | Frequency | Meaning |
|---|---|---|
| **Must-Have** | ≥70% (7–10 pages) | Nearly universal — omitting it signals thin coverage |
| **Recommended** | 40–69% (4–6 pages) | Common enough that its absence is noticeable |
| **Opportunity** | 10–39% (1–3 pages) | Rare — a differentiation angle worth owning |

Ties within a tier are broken by average salience across the pages that contain the entity (a Primary-level mention outranks a Low-level one).

Every tier is derived strictly from entities actually found on at least one fetched page — there is no "0-occurrence" tier, since that would require sourcing candidate entities from outside the fetched evidence. (Entities unique to Your Page that no competitor covers are instead called out in the Gap Analysis section, not as a separate matrix tier.)

## Example

Worked example for keyword `"project management software"`, URL mode with Your Page included (columns abbreviated to 5 competitor positions here for readability — the real output has all 10):

### Entity × Page Matrix

| Entity | Type | Pos 1 | Pos 2 | Pos 3 | Pos 4 | Pos 5 | ... | Your Page | Pages (of 10) |
|---|---|---|---|---|---|---|---|---|---|
| Gantt chart | Concept | Primary | High | Primary | High | Medium | ... | High | 9 |
| Kanban board | Concept | High | Primary | High | — | High | ... | — | 8 |
| Asana | Competitor | High | Medium | — | High | — | ... | — | 6 |
| Trello | Competitor | Medium | High | Medium | — | Medium | ... | Medium | 6 |
| Resource allocation | Concept | Medium | — | High | Medium | — | ... | — | 5 |
| Gantt.com | Organization | — | — | — | Medium | — | ... | — | 2 |
| Critical path method | Concept | — | Medium | — | — | — | ... | High | 2 |
| Scrum | Concept | — | — | Low | — | Medium | ... | — | 3 |

### Prioritized Entity List

**Must-Have (≥7/10 pages)**
1. **Gantt chart** — 9/10 pages, avg salience High. Your Page: covered (High).
2. **Kanban board** — 8/10 pages, avg salience High. Your Page: **missing** — top gap to close.

**Recommended (4–6/10 pages)**
3. **Asana** — 6/10 pages, avg salience Medium. Your Page: missing.
4. **Trello** — 6/10 pages, avg salience Medium. Your Page: covered (Medium).
5. **Resource allocation** — 5/10 pages, avg salience Medium. Your Page: missing.

**Opportunity (1–3/10 pages)**
6. **Scrum** — 3/10 pages, avg salience Low. Low competitive pressure, worth a light mention.
7. **Critical path method** — 2/10 pages, avg salience Medium. Your Page: covered (High) — an existing differentiation angle, not a gap.

### Gap Analysis (URL mode excerpt)

- **Missing, high priority:** Kanban board (Must-Have, 8/10 competitors), Asana (Recommended, 6/10), Resource allocation (Recommended, 5/10)
- **Already covered:** Gantt chart, Trello, Critical path method

## Output format

1. **Header** — keyword/URL analyzed, mode, number of pages successfully analyzed
2. **Executive Summary** — 2-4 sentences on the competitive entity landscape
3. **Entity × Page Matrix** — full table
4. **Prioritized Entity List** — Must-Have → Recommended → Opportunity, each entity with its page-count evidence
5. **Gap Analysis** *(URL mode only)* — Must-Have/Recommended entities missing from Your Page vs. already covered
6. **Entity Relationship Diagram** *(only if 5+ entities have real relationships)* — reuses the Visualizer pattern from `entity-seo-analyst`, with the Primary Entity(ies) at the center
7. **Recommendations** — prioritized, each tied to a specific matrix finding

## Reference material

`entity-stacking-and-authority.md` distills the three source articles the user provided:
- **Entity stacking** (brownbagmarketing): associating a brand with trusted, category-relevant entities/citations builds AEO-recognized authority; industry-specific priority entities (e.g. Gartner/G2 for SaaS, Mayo Clinic for health).
- **Entity authority** (Search Engine Journal): three signals — Recognition, Relationships, Corroboration — and a four-phase framework (Entity Research → Gap Analysis → Execution → Assessment); "concentrated authority" on a limited set of core entities beats scattered coverage.
- **Entity-based SEO** (HubSpot): entities vs. keywords distinction; five-step framework (define core topics, mine SERP/Wikipedia, use semantic tools, build topic clusters, reinforce with schema).

This grounds the "why" behind frequency-based prioritization: recurring entities across top-ranking pages are the concentrated, corroborated signals search/AI systems already recognize as authoritative for the topic.

## Processing model

Sequential, single-pass: the skill fetches and analyzes each page one at a time within the main conversation, building the matrix incrementally. No subagent/parallel orchestration — output stays fully visible to the user as it works, at the cost of being slower for the full 10-11 page set.

## Addendum (post-implementation): the SERP Page as its own weighted matrix source

The original ask included logging entities from the search results page itself, separately from clicking through to each ranking page — this was dropped during the workflow-step design above and added back in after initial implementation. The shipped skill now includes it as follows:

- **New Step 3** ("Log entities from the SERP page itself"): before fetching any competitor page, call `web_search` with the resolved keyword and extract entities from the result titles/snippets — this is what a user sees on the results page before clicking anything.
- **New matrix column**: "SERP Page" sits alongside the 10 competitor-position columns and (in URL mode) "Your Page."
- **Weighting**: an entity present on the SERP Page counts as **2** toward its frequency (not 1), and the tier-band denominator becomes N' = N + 2 (competitor pages fetched, plus 2 for the SERP Page) rather than N. This is documented in full, with worked examples, in `priority-tier-rubric.md`'s "SERP Page weighting" section. The weighting is strong enough to move an entity a full tier — e.g. an entity on only 3/10 competitor pages plus the SERP Page (weighted count 5) lands in Recommended, where a purely-competitor-sourced 3/10 would be Opportunity.
- **Rationale**: an entity Google itself surfaces directly on the results page (via a title or snippet) is a stronger relevance/recognition signal than any single competitor's independent editorial choice to include it — this ties into the Recognition signal already documented in `entity-stacking-and-authority.md`.
- **Failure handling**: if `web_search` fails or returns no usable entities, the skill proceeds without the SERP Page (N' = N, no weighting bonus applied to any entity) rather than blocking the run.

This required renumbering SKILL.md's steps from 10 to 11 total; all cross-references across SKILL.md and the four reference docs were updated and verified for consistency as part of this change.
