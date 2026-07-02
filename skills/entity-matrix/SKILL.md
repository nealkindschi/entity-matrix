---
name: entity-matrix
description: Use when the user gives a keyword or a URL and wants to know which named entities the top-ranking competitor pages for that topic share, how important each entity is to include, and (if a URL is given) which of those entities their own page is missing. Builds an entity x page coverage matrix from the search results page itself plus the top 10 organic SERP results, and ranks entities into Must-Have / Recommended / Opportunity tiers by cross-page frequency, weighting entities found directly on the search results page more heavily.
---

# Entity Matrix

Takes a keyword or a URL, logs the entities Google itself surfaces on the search results page, pulls the top 10 organically-ranking pages for that keyword, extracts the named entities from every page, and builds a matrix showing which pages (and the results page itself) contain which entities. Entities that recur across most sources are ranked as must-haves — with entities found directly on the search results page weighted more heavily than any single competitor's editorial choice — and entities that appear on only a few pages are ranked as differentiation opportunities. If given a URL, the report also shows exactly which of those entities the user's own page is missing.

This is a competitive, multi-page extension of single-page entity auditing: instead of asking "what entities are on this page," it asks "what entities does this whole topic's top-ranking set agree matter, and where does that leave one specific page."

## Input

- **A keyword**, e.g. `run entity-matrix on "project management software"` — OR
- **A URL**, e.g. `run entity-matrix on https://example.com/your-page`

No other input is required. This skill prefers a connected **Semrush MCP** for SERP data, and falls back to a live `web_search` for the competitor URL list if Semrush is unavailable or returns no organic results for the term (see Step 2).

## Style

The output is a working document, not an essay — optimize for scanning, not reading start to finish.

- **Tables and lists over prose.** Anywhere data has more than 2 attributes per item (an entity's tier, count, salience, coverage status), use a table. Never write "Entity X appears on Y pages with Z salience" as a sentence when it fits a table row.
- **No fluff.** Cut throat-clearing ("It's worth noting that...", "As we can see..."), restated context, and generic SEO-advice filler. Every line should be a specific claim tied to specific evidence from this run.
- **One line per item.** Recommendations, gaps, and entity list entries are each a single line — entity, evidence, verdict. Not a paragraph.
- **Executive Summary is bullets, not paragraphs.** See Output Format.

## Step 1: Resolve the keyword

- If the input is a keyword, use it directly.
- If the input is a URL, `web_fetch` the page first and infer its target keyword from the title tag, H1, and meta description — pick the phrase that most specifically describes what the page is about and would plausibly be typed into a search box. State the inferred keyword in the output header so the user can correct it if wrong. Treat this URL as **Your Page** for the rest of the workflow (see Step 9).

## Step 2: Get the SERP

Call the Semrush MCP's `keyword_research` toolkit, `phrase_organic` report:
- `phrase` = the resolved keyword
- `positions_type` = `organic`
- `display_limit` = `10`
- `database` = `us`, unless the user specifies a different country/region

This returns the top 10 organically-ranking URLs and their positions — up to 10 competitor pages, plus Your Page in URL mode.

**Fallback:** If the Semrush MCP is not connected, the call errors, or it returns zero/near-zero organic results for the term (a real outcome for low-volume or emerging-topic keywords, not just a connection failure), fall back to a live `web_search` for the resolved keyword and take the top 10 organic result URLs from that as the competitor page list instead. Note in the report header that the competitor URL list came from live web search rather than Semrush, and why (e.g. "Semrush returned 0 organic results for this term"). This fallback covers Step 2 only — it does not replace Step 3's separate SERP Page extraction, which still needs its own `web_search` call and is logged independently even when this fallback is in use (reuse the same search results for both if it's efficient to do so, but keep the two purposes — competitor URL list vs. SERP Page entity log — conceptually distinct in the output).

If either Semrush or the web_search fallback returns fewer than 10 organic results, proceed with what's available and state the actual count in the report header and in all tier-threshold calculations (see `references/priority-tier-rubric.md`).

## Step 3: Log entities from the SERP page itself

Before clicking through to any competitor page, call `web_search` with the resolved keyword. The search results — titles, snippets, and any AI-generated overview — are themselves a page: what Google displays before anyone clicks anything, and what Google itself has judged directly relevant to the query. Extract every named entity visible in the result titles and snippets, using `references/entity-type-taxonomy.md` to classify each — load it now if you haven't already. Record on-page salience the same way as Step 5: an entity in a result title rates High or Primary; an entity only in a snippet rates Medium or Low.

Treat this as its own distinct **SERP Page** source — separate from the 10 competitor pages and from Your Page. It gets folded into the matrix as its own column in Step 7 and carries extra weight in the tier math in Step 8, because Google surfacing an entity directly on the results page is a stronger relevance signal than any single competitor's independent editorial choice to include it.

If `web_search` fails or returns no usable entities, note the SERP Page as unavailable and proceed without it — do not block the rest of the workflow, and do not apply the SERP Page weighting bonus to any entity (see `references/priority-tier-rubric.md`).

## Step 4: Fetch every page

`web_fetch` each of the (up to 10) competitor URLs from Step 2, plus Your Page's URL if this is URL-input mode. If a fetch fails, note that URL as unreachable, exclude it from the matrix and from all frequency denominators, and continue with the rest — don't abort the whole run over one bad fetch.

## Step 5: Extract entities per page

For each successfully-fetched page, extract every named entity: organizations, products, people, technologies, competitors, and core concepts specific to the topic. Use `references/entity-type-taxonomy.md` to classify each entity's type — you should already have it loaded from Step 3.

For each entity found on a page, record its on-page salience:

- **Primary** — the page's main subject
- **High** — a full section/heading or a paragraph of description devoted to it
- **Medium** — mentioned with some description or context, not just named
- **Low** — named once, in passing, with no elaboration

## Step 6: Normalize entity names across pages

Before building the matrix, collapse alias/brand/casing variants of the same real-world entity into one row — across the SERP Page's entities (Step 3) and every competitor page's entities (Step 5) alike, using the same rules for both. Load `references/entity-normalization-guide.md` now and apply its rules. Getting this right matters more here than in a single-page audit, because normalization errors distort the frequency counts that drive the whole priority ranking.

## Step 7: Build the matrix

Rows = the union of all normalized entities found across the SERP Page and every successfully-fetched competitor page. Columns = a **SERP Page** column (from Step 3), each competitor page (labeled by SERP position, #1-#10), plus a "Your Page" column if in URL-input mode. Cell value = the salience level from Step 3 or Step 5, or blank if the entity doesn't appear there.

## Step 8: Classify priority tiers

Load `references/priority-tier-rubric.md` now. For each entity row, compute its weighted frequency against the SERP-inclusive denominator per the rubric — competitor pages count as 1 each, the SERP Page counts as 2, and "Your Page" is never counted — and assign it to Must-Have (≥70%), Recommended (40-69%), or Opportunity (10-39%). Break ties within a tier using average salience per the rubric's scoring table.

## Step 9: Gap analysis (URL-input mode only)

Cross-reference the matrix's "Your Page" column against the tier assignments and build the Gap Analysis table (see Output Format). Each entity's status is one of:

- **Missing (high priority)** — Must-Have or Recommended entity absent from Your Page's column. These are the report's top action items.
- **Covered** — entity present in Your Page's column, regardless of tier.
- **Unique to Your Page** — entity present in Your Page's column but on zero competitor pages and not on the SERP Page. An existing differentiation asset, not a gap.

## Step 10: Write the Executive Summary and Recommendations

Load `references/entity-stacking-and-authority.md` now. Use it to ground *why* the frequency counts matter (recognition, concentrated authority, corroboration) — but keep the output itself terse; the reference is for your reasoning, not something to reproduce in prose. Call out any entity whose Must-Have or Recommended status is driven by SERP Page presence specifically — that's Google's own recognition signal, not just a competitor's editorial choice. Every recommendation must cite a specific entity, its page-count evidence (including whether it came from the SERP Page), and (in URL mode) whether Your Page currently covers it — in one line each, per the Output Format below. See "Style" above: no scene-setting, no restating the tier definitions, no paragraph-length justifications.

## Step 11: Entity relationship diagram (optional)

If there are 5 or more entities with genuine relationships worth showing (e.g., competitor entities that compete with each other, technologies that integrate with the topic's core product), render a diagram: call `visualize:read_me` with the `diagram` module, then `visualize:show_widget`, with the topic's Primary Entity (or Your Page's primary entity, in URL mode) at the center. If the entity set is sparse or relationships are weak, skip the diagram — a table is sufficient and forcing a diagram onto a sparse page adds noise, not signal. The Primary Entity placed at the center should be chosen using the same "concentrated authority" reasoning from `references/entity-stacking-and-authority.md` (already loaded in Step 10) — the diagram should visually reinforce which entities the report says to concentrate on, not just list everything found.

## Output Format

```markdown
# Entity Matrix: [Keyword]
**Mode:** Keyword-only / Your Page vs. competitors
**Competitor pages analyzed:** [N] of 10 (source: Semrush / web_search fallback — note why if fallback) — [unreachable URLs, if any]
**SERP Page:** included, weighted 2x / unavailable (why)
**Your Page:** [URL] (if URL-input mode)

## Executive Summary
- **Landscape:** one line on entity coverage across the SERP
- **Biggest gap:** one line (URL mode only)
- **Biggest opportunity:** one line

## Entity x Page Matrix
| Entity | Type | SERP Page | Pos 1 | Pos 2 | ... | Pos 10 | Your Page | Pages (of N', weighted) |
|---|---|---|---|---|---|---|---|---|
| ... | ... | Primary/High/Medium/Low or blank | Primary/High/Medium/Low or blank | ... | ... | ... | ... | count |

## Prioritized Entity List
### Must-Have (≥70%)
| Entity | Weighted | Avg Salience | Your Page |
|---|---|---|---|
| [Entity] | [count]/[N'] ([N raw]+SERP if present) | [level] | covered ([level]) / missing (URL mode only) |

### Recommended (40-69%)
| Entity | Weighted | Avg Salience | Your Page |
|---|---|---|---|

### Opportunity (10-39%)
| Entity | Weighted | Avg Salience | Your Page |
|---|---|---|---|

## Gap Analysis (URL mode only)
| Entity | Tier | Status |
|---|---|---|
| [Entity] | Must-Have/Recommended/Opportunity | Missing (high priority) / Covered / Unique to Your Page |

## Entity Relationship Diagram (if warranted)
[Diagram, or omit this section entirely if skipped per Step 11]

## Recommendations
1. [Entity] — [tier, weighted evidence] → [one-line action]
2. ...
```

## Quality Gate

- Did you get the competitor URL list (Step 2) from Semrush or, only if Semrush was unavailable/empty, the disclosed `web_search` fallback — not a silent guess?
- Did you separately call `web_search` to log the SERP Page itself (Step 3), rather than skipping it or conflating it with the competitor pages?
- Was the SERP Page's 2x weighting actually applied in the tier math (Step 8), per `references/priority-tier-rubric.md` — not just noted in the matrix as a column with no effect on tiers?
- Did every fetch failure get excluded and disclosed, rather than silently skipped or silently causing the whole run to fail?
- Is every entity's type consistent across every page it appears on, including the SERP Page (per the taxonomy's cross-page consistency rule)?
- Did normalization actually run before tier classification — would two obvious aliases (e.g. "Trello" and "trello.com") ever end up as separate rows?
- Does every entity in the Prioritized Entity List table show its weighted page-count breakdown (e.g. "5/12 (3 competitor pages + SERP Page)"), not just a bare number? Never present a ranked entity without it.
- In URL mode, does every Must-Have/Recommended gap actually get named in the Gap Analysis table?
- Is every section tables/lists per the Style guidance above, with no paragraph-length entries?

## What to Ignore

- **Generic filler entities** that would appear on nearly any page in any topic (e.g., "website," "content," "user") — these aren't meaningful signals, don't extract them.
- **Navigation, footer, and sidebar entities** — sitewide, not page-specific; focus on body content.
- **Speculative 0-occurrence entities.** Don't invent candidate entities that weren't actually found on a fetched page just to fill out the Opportunity tier — every row must trace back to real evidence (see `references/priority-tier-rubric.md`).

## Bundled references

Load from `references/` only when the step calls for them — don't preload all of them up front.

- **`entity-type-taxonomy.md`** — entity classification system, first used in Step 3 when classifying SERP Page entities, and again in Step 5 when extracting/classifying entities from competitor pages
- **`entity-normalization-guide.md`** — rules for collapsing alias/brand variants, used in Step 6 before building the matrix
- **`priority-tier-rubric.md`** — frequency thresholds, SERP Page weighting, and salience tie-breaking, used in Step 8 when classifying tiers
- **`entity-stacking-and-authority.md`** — why frequency-based ranking is meaningful, used in Step 10 when writing the summary and recommendations, and referenced again in Step 11 when choosing the diagram's central entity
