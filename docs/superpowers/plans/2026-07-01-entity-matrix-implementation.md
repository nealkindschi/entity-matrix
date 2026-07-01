# entity-matrix Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `entity-matrix` standalone Claude Code skill: given a keyword or URL, it pulls the top-10 organic SERP results via Semrush, extracts and scores named entities from each page, builds an entity × page coverage matrix, and outputs a prioritized must-have/opportunity list.

**Architecture:** A single skill package (`skills/entity-matrix/SKILL.md` + four reference docs) in a new standalone repo, structured and packaged identically to the existing `entity-audit` repo. No application code, no server, no tests in the traditional sense — the "product" is a markdown skill prompt plus its reference material. Validation is a live end-to-end dry run against a real keyword, not unit tests.

**Tech Stack:** Markdown (SKILL.md + references), git. Runtime dependencies at execution time: Semrush MCP (`keyword_research` → `phrase_organic`), `web_fetch`, and (conditionally) the Visualizer (`visualize:read_me` / `visualize:show_widget`) for the entity relationship diagram.

---

## Scope Check

This is one cohesive deliverable (one skill, one repo) — not multiple independent subsystems. No further decomposition needed.

## File Structure

```
/Users/nealkindschi/Claude/Entity matrix/     (repo root, already git-initialized)
  README.md                                   [Task 1]
  LICENSE                                     [Task 1]
  docs/superpowers/specs/2026-07-01-entity-matrix-design.md   (already exists)
  docs/superpowers/plans/2026-07-01-entity-matrix-implementation.md  (this file)
  skills/
    entity-matrix/
      SKILL.md                                [Task 6]
      references/
        entity-type-taxonomy.md               [Task 2]
        entity-normalization-guide.md         [Task 3]
        priority-tier-rubric.md               [Task 4]
        entity-stacking-and-authority.md      [Task 5]
```

Each reference file has one responsibility: taxonomy (what type is this entity), normalization (which rows are actually the same entity), tier rubric (how do we rank rows), and stacking/authority (why frequency-based ranking is the right heuristic). `SKILL.md` is the orchestrator that loads them at the point each is needed, matching the `entity-audit` convention of "load from references/ only when the step calls for them."

---

### Task 1: Repo scaffolding

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/README.md`
- Create: `/Users/nealkindschi/Claude/Entity matrix/LICENSE`
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references/.gitkeep` (placeholder so the directory exists before Task 2 populates it — deleted implicitly once real files land)

- [ ] **Step 1: Create the references directory**

```bash
mkdir -p "/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references"
```

- [ ] **Step 2: Write the LICENSE (Apache 2.0, matching entity-audit)**

```bash
curl -s https://www.apache.org/licenses/LICENSE-2.0.txt -o "/Users/nealkindschi/Claude/Entity matrix/LICENSE"
```

Expected: a file at that path starting with `                                 Apache License`. If `curl` fails (no network), instead copy the LICENSE file from `/Users/nealkindschi/Desktop/OpenCode Projects/superseo-skills-main/skills/entity-audit/../../LICENSE` if present, or from any other Apache-2.0-licensed repo on disk.

- [ ] **Step 3: Write the README**

Create `/Users/nealkindschi/Claude/Entity matrix/README.md` with this exact content:

```markdown
# entity-matrix

A standalone skill that turns a keyword or URL into a competitive entity coverage matrix. No API keys beyond a connected Semrush MCP.

## What it does

1. Takes a keyword, or a URL (its target keyword is inferred from the page)
2. Pulls the top 10 organically-ranking pages for that keyword via Semrush
3. Fetches each page and extracts every named entity, scoring its on-page salience
4. Builds an entity × page matrix showing which pages contain which entities
5. Ranks entities into Must-Have / Recommended / Opportunity tiers based on how many competitor pages contain them
6. If given a URL, adds a gap analysis: which high-priority entities your page is missing vs. already covers

## Install

Copy the `skills/` folder into your skills directory:

```bash
cp -r skills/entity-matrix ~/.claude/skills/
```

Or symlink:

```bash
ln -s "$(pwd)/skills/entity-matrix" ~/.claude/skills/entity-matrix
```

## Requirements

- A connected Semrush MCP server (used for the `phrase_organic` SERP report). This skill does not fall back to generic web search for SERP data.

## Usage

```
run entity-matrix on "project management software"
run entity-matrix on https://example.com/your-page
```

## Structure

```
skills/
  entity-matrix/
    SKILL.md                              # Main skill prompt
    references/
      entity-type-taxonomy.md             # Entity classification system
      entity-normalization-guide.md       # Collapsing alias/brand variants across pages
      priority-tier-rubric.md             # Frequency + salience -> Must-Have/Recommended/Opportunity
      entity-stacking-and-authority.md    # Why frequency-based prioritization works
```

## License

Apache License 2.0
```

- [ ] **Step 4: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add README.md LICENSE skills/entity-matrix/references/.gitkeep
git commit -m "Scaffold entity-matrix repo (README, LICENSE, directory layout)"
```

---

### Task 2: `entity-type-taxonomy.md`

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references/entity-type-taxonomy.md`

- [ ] **Step 1: Write the file**

```markdown
# Entity Type Taxonomy

entity-matrix loads this when extracting and classifying entities from each fetched page (SKILL.md Step 4). Use it to resolve ambiguous cases and to keep entity typing consistent across all ~10 pages — consistent typing is what makes the matrix rows comparable.

## Primary entity types

| Type | Definition | Examples |
|---|---|---|
| **Organization** | A company, brand, institution, agency, or group | Asana, Gartner, Mayo Clinic |
| **Product** | A named tangible or software product/feature line | Gmail, Kanban board (as a named feature), iPhone |
| **Person** | A named individual (exec, author, quoted expert) | Elon Musk, a cited analyst |
| **Technology** | A named technology, framework, protocol, integration | OAuth, React, Zapier integration |
| **Competitor** | Any organization/product presented as an alternative in the same category as the page's main subject | Trello (on a page about Asana) |
| **Concept** | An abstract idea, methodology, or category term with its own identity | Kanban board (as a methodology), critical path method, resource allocation |

This is intentionally a smaller set than a general-purpose entity audit uses (no Place, Event, Creative Work, Law/Regulation categories) — entity-matrix is scoped to competitive/topical entities relevant to ranking for a keyword, not full page semantics.

## Disambiguation rules

**1. Follow the page's usage context.** "Notion" on a page about productivity software is a Product/Competitor. The same word elsewhere could be something else — always resolve from how *this* page uses it.

**2. Product vs. Concept.** If the term is a specific named thing sold or built by an organization ("Gantt chart" as implemented in Asana's UI), it can still be classified as **Concept** if it's discussed as a general methodology rather than a specific vendor feature — most competitive-analysis entities like "Kanban board," "Gantt chart," and "critical path method" are Concepts even when a specific product also implements them, unless the page is specifically comparing named product features.

**3. Competitor vs. Organization.** Classify as **Competitor** only when the entity is a rival offering in the same category as the page's main subject (e.g., on a project-management-software page, Asana/Trello/Monday.com are Competitors). An organization that's merely referenced for corroboration (e.g., "Gartner named X a leader") is **Organization**, not Competitor.

**4. When genuinely ambiguous, prefer the more specific type** over a vaguer one — Technology over Concept, Competitor over Organization, Product over Concept.

## Cross-page consistency

Because entity-matrix compares the *same* entity across up to 11 pages, keep the type assignment for a given entity **the same across every page it appears on**, even if one page emphasizes it differently than another. If page 3 discusses "Kanban board" as a general methodology and page 7 discusses it as a specific product feature, still record it as one Concept row — type drift across pages breaks the matrix.

## Sub-entity detection

Extract a sub-entity separately from its parent only if the page gives it independent identity: its own heading or paragraph, or attributes (pricing, specs) distinct from the parent. Don't extract sub-entities that only appear in an undescribed list.
```

- [ ] **Step 2: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/references/entity-type-taxonomy.md
git commit -m "Add entity-type-taxonomy reference for entity-matrix"
```

---

### Task 3: `entity-normalization-guide.md`

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references/entity-normalization-guide.md`

- [ ] **Step 1: Write the file**

```markdown
# Entity Normalization Guide

entity-matrix loads this during SKILL.md Step 5, after extracting entities from all fetched pages and before building the matrix. Its job: make sure the same real-world entity always becomes exactly one row, regardless of how each page happens to phrase it.

## Why this matters here specifically

Every other step in this skill operates on a single page at a time. Normalization is the one step that looks across *all* pages at once — get it wrong and the frequency counts that drive the whole priority ranking (Must-Have vs. Opportunity) are wrong too. A "Must-Have" entity mentioned on 8 pages can look like eight different "Recommended" entities at 1 page each if names aren't collapsed first.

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
```

- [ ] **Step 2: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/references/entity-normalization-guide.md
git commit -m "Add entity-normalization-guide reference for entity-matrix"
```

---

### Task 4: `priority-tier-rubric.md`

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references/priority-tier-rubric.md`

- [ ] **Step 1: Write the file**

```markdown
# Priority Tier Rubric

entity-matrix loads this during SKILL.md Step 7, after the entity × page matrix is built, to classify every row into a priority tier and order the final prioritized list.

## Tier thresholds

Based on the number of *competitor* pages (out of up to 10 — excludes the "Your Page" column, which is never counted toward frequency) that contain the entity:

| Tier | Frequency | Meaning |
|---|---|---|
| **Must-Have** | ≥ 70% of pages analyzed (7-10 out of 10) | Nearly universal on the SERP — omitting it signals thin coverage relative to what's already ranking |
| **Recommended** | 40-69% (4-6 out of 10) | Common enough that its absence would be noticeable to a competitive reviewer |
| **Opportunity** | 10-39% (1-3 out of 10) | Rare on the SERP — a differentiation angle, not yet table-stakes |

If fewer than 10 pages were successfully fetched (see SKILL.md error handling), recompute the percentage thresholds against the actual number of pages analyzed, not a fixed denominator of 10. Example: if only 8 pages were fetched, Must-Have is ≥70% of 8 = ≥5.6, i.e. 6-8 pages.

There is no tier for 0-occurrence entities — every row in the matrix came from at least one fetched page by construction, so a true "appears nowhere" entity can't be represented here. (Entities present only on "Your Page" and absent from every competitor are surfaced in the Gap Analysis section instead, as an existing strength — not as a matrix tier.)

## Salience scoring, for tie-breaking

When ordering entities *within* a tier, break ties using average salience across the pages where the entity appears. Convert each page's salience rating to a number, average across the pages containing the entity, and rank descending:

| Salience | Score |
|---|---|
| Primary | 4 |
| High | 3 |
| Medium | 2 |
| Low | 1 |

### Worked example

Two Must-Have entities, both present on 8/10 pages:

- **Entity A**: salience ratings across its 8 pages = Primary, High, High, Primary, High, Medium, High, Primary → average = (4+3+3+4+3+2+3+4)/8 = 3.25
- **Entity B**: salience ratings = Medium, Medium, High, Low, Medium, Medium, High, Medium → average = (2+2+3+1+2+2+3+2)/8 = 2.125

Entity A ranks above Entity B in the Must-Have list, despite identical page-frequency, because it's more prominent where it appears.

## Applying this to the final list

Order the "Prioritized Entity List" section of the output as: all Must-Have entities (by descending avg. salience), then all Recommended entities (by descending avg. salience), then all Opportunity entities (by descending avg. salience). Every entity in the report must show its page-count and tier — never present a ranked entity without that evidence.
```

- [ ] **Step 2: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/references/priority-tier-rubric.md
git commit -m "Add priority-tier-rubric reference for entity-matrix"
```

---

### Task 5: `entity-stacking-and-authority.md`

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/references/entity-stacking-and-authority.md`

- [ ] **Step 1: Write the file**

```markdown
# Entity Stacking and Authority

entity-matrix loads this when writing the Executive Summary and Recommendations sections of the output (SKILL.md Steps 9-10), to ground *why* frequency-based prioritization is the right heuristic — not just to report the numbers, but to explain their significance the way a semantic SEO practitioner would.

## Why "appears on most competitor pages" signals a must-have

Three ideas, drawn from current entity-SEO / AEO practice, explain why the matrix's frequency count is a meaningful proxy for importance rather than an arbitrary statistic:

**1. Entities vs. keywords.** Search and AI-answer systems build a semantic graph of a topic, not a bag of keywords. An entity is "a distinct concept, person, place, or thing search engines identify and connect within the Knowledge Graph" — as opposed to a keyword, which is just a text string. When the same entity recurs across most top-ranking pages for a keyword, that's evidence the system's own semantic graph for this topic expects that node to be present. (Source: HubSpot, "Entity-Based SEO.")

**2. Entity authority has three signals: Recognition, Relationships, Corroboration.** A page needs to be *recognized* as addressing the right entities, show the right *relationships* between them, and be *corroborated* by external sources. The matrix's frequency count is a direct proxy for Recognition at the SERP level: if 8 of 10 ranking pages recognize an entity as part of this topic, a 9th page that omits it is under-recognized relative to the field. The source framework also stresses "concentrated authority" — building strength on a limited number of core entities beats scattering shallow coverage across many. That's why the tiers here (Must-Have vs. Opportunity) matter more than a flat list: they tell you where to concentrate. (Source: Search Engine Journal, "Entity Authority in AI Search.")

**3. Entity stacking: association builds recognized authority.** Beyond on-page entities, some category-standard entities function as authority citations rather than topical subjects (e.g., Gartner/G2 for SaaS, Mayo Clinic/professional associations for health, Avvo/Justia for legal, FINRA/SEC/Investopedia for financial services). When these industry-standard authority entities are absent from a page's competitive set, or when a page fails to associate with them, it misses a corroboration signal that AI systems increasingly weight when deciding what to cite. If any such category-standard entities appear in the matrix (they will show up as Organization-type entities if competitor pages cite them), call them out explicitly in the Executive Summary as corroboration signals, not just topical coverage. (Source: BrownBag Marketing, "AEO and Entity Stacking.")

## How to use this when writing Recommendations

Don't just restate the tier ("Kanban board is Must-Have"). Tie the recommendation to *why*: "8 of 10 top-ranking pages treat Kanban board as a named, described feature — its absence from Your Page is a recognition gap relative to what the topic's semantic graph already expects." That's a specific, evidence-based claim a reader can act on, in the spirit of "concentrated authority" — spend effort closing Must-Have gaps before chasing Opportunity entities.
```

- [ ] **Step 2: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/references/entity-stacking-and-authority.md
git commit -m "Add entity-stacking-and-authority reference for entity-matrix"
```

---

### Task 6: `SKILL.md`

**Files:**
- Create: `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix/SKILL.md`

- [ ] **Step 1: Write the file**

```markdown
---
name: entity-matrix
description: Use when the user gives a keyword or a URL and wants to know which named entities the top-ranking competitor pages for that topic share, how important each entity is to include, and (if a URL is given) which of those entities their own page is missing. Builds an entity x page coverage matrix from the top 10 organic SERP results and ranks entities into Must-Have / Recommended / Opportunity tiers by cross-page frequency.
---

# Entity Matrix

Takes a keyword or a URL, pulls the top 10 organically-ranking pages for that keyword, extracts the named entities from every page, and builds a matrix showing which pages contain which entities. Entities that recur across most competitor pages are ranked as must-haves; entities that appear on only a few pages are ranked as differentiation opportunities. If given a URL, the report also shows exactly which of those entities the user's own page is missing.

This is a competitive, multi-page extension of single-page entity auditing: instead of asking "what entities are on this page," it asks "what entities does this whole topic's top-ranking set agree matter, and where does that leave one specific page."

## Input

- **A keyword**, e.g. `run entity-matrix on "project management software"` — OR
- **A URL**, e.g. `run entity-matrix on https://example.com/your-page`

No other input is required. This skill requires a connected **Semrush MCP** for SERP data — it does not fall back to generic web search if Semrush is unavailable (see Step 2).

## Step 1: Resolve the keyword

- If the input is a keyword, use it directly.
- If the input is a URL, `web_fetch` the page first and infer its target keyword from the title tag, H1, and meta description — pick the phrase that most specifically describes what the page is about and would plausibly be typed into a search box. State the inferred keyword in the output header so the user can correct it if wrong. Treat this URL as **Your Page** for the rest of the workflow (see Step 8).

## Step 2: Get the SERP

Call the Semrush MCP's `keyword_research` toolkit, `phrase_organic` report:
- `phrase` = the resolved keyword
- `positions_type` = `organic`
- `display_limit` = `10`
- `database` = `us`, unless the user specifies a different country/region

This returns the top 10 organically-ranking URLs and their positions — the "first page of results."

If the Semrush MCP is not connected or the call errors, **stop and tell the user directly** that this skill requires Semrush for SERP data; do not substitute a different search method.

If Semrush returns fewer than 10 organic results, proceed with what's available and state the actual count in the report header and in all tier-threshold calculations (see `references/priority-tier-rubric.md`).

## Step 3: Fetch every page

`web_fetch` each of the (up to 10) competitor URLs from Step 2, plus Your Page's URL if this is URL-input mode. If a fetch fails, note that URL as unreachable, exclude it from the matrix and from all frequency denominators, and continue with the rest — don't abort the whole run over one bad fetch.

## Step 4: Extract entities per page

For each successfully-fetched page, extract every named entity: organizations, products, people, technologies, competitors, and core concepts specific to the topic. Use `references/entity-type-taxonomy.md` to classify each entity's type — load it now if you haven't already.

For each entity found on a page, record its on-page salience:

- **Primary** — the page's main subject
- **High** — a full section/heading or a paragraph of description devoted to it
- **Medium** — mentioned with some description or context, not just named
- **Low** — named once, in passing, with no elaboration

## Step 5: Normalize entity names across pages

Before building the matrix, collapse alias/brand/casing variants of the same real-world entity into one row. Load `references/entity-normalization-guide.md` now and apply its rules. Getting this right matters more here than in a single-page audit, because normalization errors distort the frequency counts that drive the whole priority ranking.

## Step 6: Build the matrix

Rows = the union of all normalized entities found across every successfully-fetched page. Columns = each competitor page (labeled by SERP position, #1-#10) plus a "Your Page" column if in URL-input mode. Cell value = the salience level from Step 4, or blank if the entity doesn't appear on that page.

## Step 7: Classify priority tiers

Load `references/priority-tier-rubric.md` now. For each entity row, compute the percentage of *competitor* pages (never counting "Your Page") that contain it, and assign it to Must-Have (>=70%), Recommended (40-69%), or Opportunity (10-39%). Break ties within a tier using average salience per the rubric's scoring table.

## Step 8: Gap analysis (URL-input mode only)

Cross-reference the matrix's "Your Page" column against the tier assignments:

- **Missing, high priority** — Must-Have or Recommended entities absent from Your Page's column. These are the report's top action items.
- **Already covered** — entities present in Your Page's column, regardless of tier.
- **Unique to Your Page** — entities present in Your Page's column but on zero competitor pages. Call these out as an existing differentiation asset, not a gap.

## Step 9: Write the Executive Summary and Recommendations

Load `references/entity-stacking-and-authority.md` now. Use it to explain *why* the frequency counts matter (recognition, concentrated authority, corroboration) rather than just restating tier labels. Every recommendation must cite a specific entity, its page-count evidence, and (in URL mode) whether Your Page currently covers it.

## Step 10: Entity relationship diagram (optional)

If there are 5 or more entities with genuine relationships worth showing (e.g., competitor entities that compete with each other, technologies that integrate with the topic's core product), render a diagram: call `visualize:read_me` with the `diagram` module, then `visualize:show_widget`, with the topic's Primary Entity (or Your Page's primary entity, in URL mode) at the center. If the entity set is sparse or relationships are weak, skip the diagram — a table is sufficient and forcing a diagram onto a sparse page adds noise, not signal.

## Output Format

```markdown
# Entity Matrix: [Keyword]
**Mode:** Keyword-only / Your Page vs. competitors
**Pages analyzed:** [N] of 10 (note any unreachable URLs excluded)
**Your Page:** [URL] (if URL-input mode)

## Executive Summary
2-4 sentences: the competitive entity landscape for this keyword, the biggest gap (if URL mode), the biggest opportunity.

## Entity x Page Matrix
| Entity | Type | Pos 1 | Pos 2 | ... | Pos 10 | Your Page | Pages (of N) |
|---|---|---|---|---|---|---|---|
| ... | ... | Primary/High/Medium/Low or blank | ... | ... | ... | ... | count |

## Prioritized Entity List
### Must-Have (>=70% of pages)
1. **[Entity]** — [count]/[N] pages, avg salience [level]. Your Page: [covered ([level]) / missing]. (URL mode only)
...
### Recommended (40-69%)
...
### Opportunity (10-39%)
...

## Gap Analysis (URL mode only)
- **Missing, high priority:** ...
- **Already covered:** ...
- **Unique to Your Page:** ...

## Entity Relationship Diagram (if warranted)
[Diagram, or omit this section entirely if skipped per Step 10]

## Recommendations (prioritized)
1. Highest-leverage fix first, citing the specific entity and its evidence
2. ...
```

## Quality Gate

- Did you actually call Semrush for SERP data, not guess or use generic web search?
- Did every fetch failure get excluded and disclosed, rather than silently skipped or silently causing the whole run to fail?
- Is every entity's type consistent across every page it appears on (per the taxonomy's cross-page consistency rule)?
- Did normalization actually run before tier classification — would two obvious aliases (e.g. "Trello" and "trello.com") ever end up as separate rows?
- Does every entity in the Prioritized Entity List show its page-count evidence? Never present a ranked entity without it.
- In URL mode, does every Must-Have/Recommended gap actually get named in the Gap Analysis section?

## What to Ignore

- **Generic filler entities** that would appear on nearly any page in any topic (e.g., "website," "content," "user") — these aren't meaningful signals, don't extract them.
- **Navigation, footer, and sidebar entities** — sitewide, not page-specific; focus on body content.
- **Speculative 0-occurrence entities.** Don't invent candidate entities that weren't actually found on a fetched page just to fill out the Opportunity tier — every row must trace back to real evidence (see `references/priority-tier-rubric.md`).

## Bundled references

Load from `references/` only when the step calls for them — don't preload all of them up front.

- **`entity-type-taxonomy.md`** — entity classification system, used in Step 4 when extracting/classifying entities
- **`entity-normalization-guide.md`** — rules for collapsing alias/brand variants, used in Step 5 before building the matrix
- **`priority-tier-rubric.md`** — frequency thresholds and salience tie-breaking, used in Step 7 when classifying tiers
- **`entity-stacking-and-authority.md`** — why frequency-based ranking is meaningful, used in Step 9 when writing the summary and recommendations
```

- [ ] **Step 2: Commit**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/SKILL.md
git commit -m "Add entity-matrix SKILL.md orchestrating the full workflow"
```

---

### Task 7: Install locally and smoke-test end-to-end

**Files:**
- None created — this task validates Tasks 1-6 by actually running the skill.

- [ ] **Step 1: Symlink the skill into the user's skills directory**

```bash
ln -s "/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix" ~/.claude/skills/entity-matrix
ls -la ~/.claude/skills/entity-matrix
```

Expected: a symlink pointing at `/Users/nealkindschi/Claude/Entity matrix/skills/entity-matrix`, and `ls` shows `SKILL.md` and `references/` with all 4 files.

- [ ] **Step 2: Run a live end-to-end dry run**

In a Claude Code session (this one or a fresh one), invoke:

```
run entity-matrix on "project management software"
```

Watch for, in order:
1. Does it call the Semrush `phrase_organic` report with the right params (phrase, `positions_type=organic`, `display_limit=10`, `database=us`)?
2. Does it fetch ~10 URLs and handle at least one fetch gracefully if any fail?
3. Does the resulting matrix have consistent entity rows (no obvious unmerged duplicates like "Asana" and "asana.com" as separate rows)?
4. Does the Prioritized Entity List show Must-Have/Recommended/Opportunity tiers, each with page-count evidence?
5. Is the Executive Summary substantive (ties tiers back to recognition/authority reasoning), not just a restatement of the table?

- [ ] **Step 3: Run a second dry run in URL mode**

```
run entity-matrix on <any real URL topically related to "project management software">
```

Confirm the Gap Analysis section appears and correctly separates "missing, high priority" from "already covered" from "unique to Your Page."

- [ ] **Step 4: Fix any issues found**

If either dry run surfaces a problem (wrong Semrush params, matrix inconsistencies, missing Gap Analysis logic, etc.), edit `skills/entity-matrix/SKILL.md` or the relevant reference file directly to fix it, then re-run the affected dry run to confirm the fix. Commit each fix separately with a message describing what was wrong:

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git add skills/entity-matrix/
git commit -m "Fix: <specific issue found during dry run>"
```

- [ ] **Step 5: Final commit once both dry runs pass cleanly**

```bash
cd "/Users/nealkindschi/Claude/Entity matrix"
git status
```

Expected: clean working tree (nothing to commit) — everything from Tasks 1-6 plus any dry-run fixes is already committed.

---

## Self-Review Notes

- **Spec coverage:** All spec sections have a corresponding task — repo structure (Task 1), input modes and workflow steps 1-9 (Task 6, SKILL.md Steps 1-9), priority tiers (Task 4 + Task 6 Step 7), reference material distillation (Task 5), example output format (Task 6's Output Format block, mirroring the spec's worked example), error handling (Task 6 Steps 2-3), processing model / sequential single-pass (implicit in Task 6 — no subagent dispatch instructed anywhere in SKILL.md).
- **Placeholder scan:** No TBD/TODO markers; every task has full file content, not a description of content.
- **Type consistency:** Tier names (Must-Have/Recommended/Opportunity), column labels (Pos 1-10, Your Page), and section names (Executive Summary, Entity x Page Matrix, Prioritized Entity List, Gap Analysis, Recommendations) are identical across the spec, all four reference docs, and SKILL.md.
