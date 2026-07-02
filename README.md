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
