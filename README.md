~/.claude/commands/ (5 slash commands)
Command	What it does
/create_plan	Interactive plan creation with research (opus)
/research_codebase	Document codebase as-is with parallel agents (opus)
/iterate_plan	Surgically update existing plans (opus)
/create_handoff	Create session handoff documents
/resume_handoff	Resume from a previous handoff
~/.claude/agents/ (6 sub-agents)
Agent	Status
codebase-locator	Copied verbatim
codebase-analyzer	Copied verbatim
codebase-pattern-finder	Copied verbatim
web-search-researcher	Copied verbatim
docs-locator	Adapted from thoughts-locator
docs-analyzer	Adapted from thoughts-analyzer
What changed vs originals
All thoughts/shared/ paths → docs/plans/, docs/research/, docs/handoffs/
All ENG-XXXX ticket format → generic TICKET-ID with multi-system examples
hack/spec_metadata.sh / scripts/spec_metadata.sh → inline git commands
humanlayer thoughts sync → removed entirely
linear-ticket-reader / linear-searcher agent references → removed
thoughts/allison/ / thoughts/searchable/ path handling → removed
Each command includes a note: "Override per-project in CLAUDE.md if needed"
To customize per-project
Add to your project's CLAUDE.md:


Plans are stored in <your-path> instead of docs/plans/.
Research is stored in <your-path> instead of docs/research/.