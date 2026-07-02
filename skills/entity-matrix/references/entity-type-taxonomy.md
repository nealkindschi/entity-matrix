# Entity Type Taxonomy

entity-matrix loads this when extracting and classifying entities from the SERP Page itself (SKILL.md Step 3) and from each fetched competitor page (SKILL.md Step 5). Use it to resolve ambiguous cases and to keep entity typing consistent across every source — the SERP Page, up to 10 competitor pages, and Your Page in URL mode — since consistent typing is what makes the matrix rows comparable.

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

**4. When rules 1-3 don't resolve it, prefer the more specific type** over a vaguer one — Technology over Concept, Competitor over Organization. This rule is a last resort: it never overrides rule 2's Product-vs-Concept guidance, which already has its own more specific test.

## Cross-page consistency

Because entity-matrix compares the *same* entity across the SERP Page, up to 10 competitor pages, and Your Page in URL mode, keep the type assignment for a given entity **the same across every source it appears in**, even if one source emphasizes it differently than another. If the SERP Page's snippet treats "Kanban board" as a general methodology and competitor page 7 discusses it as a specific product feature, still record it as one Concept row — type drift across sources breaks the matrix.

## Sub-entity detection

Extract a sub-entity separately from its parent only if the page gives it independent identity: its own heading or paragraph, or attributes (pricing, specs) distinct from the parent. Don't extract sub-entities that only appear in an undescribed list.
