# Contributing

Thank you for considering a contribution. This is a framework for surgical manuscript authoring — contributions are welcome from anyone building similar multi-agent systems for academic writing.

## Before you open a PR

1. **Never commit identifying content.** Personnel names, institution names, email addresses, patient material, and grant applications must not appear in any file tracked by git. Use the bracketed placeholder convention (`[INSTITUTION]`, `[PROGRAM DIRECTOR]`, etc.) in every example and template.
2. **Respect the `.gitignore`.** `knowledge/cases/`, `knowledge/grants/`, `knowledge/literature/`, `knowledge/media/`, `knowledge/research/`, `artifacts/archive/`, and `artifacts/active-documents/*/` are intentionally excluded. Do not remove those rules.
3. **Keep agent files self-contained.** Each agent's behavior should be fully described in its own `.md` file. If an agent needs context from another file, reference it explicitly.
4. **Document cascade changes.** If you change a cascade's sequence or add a new cascade type, update `agents/specialists/template-agent.md`, `CLAUDE.md`, and `context/overview.md` together.

## Scope of contributions

Welcome:

- New document templates (e.g., book chapter subtypes, registry submissions)
- New cascade types for specific use cases
- Improvements to evidence-level labeling, conflict surfacing, or gap-reporting conventions
- Better placeholder coverage (more precise `[TOKENS]`) in existing templates
- Clarity fixes to agent definitions, constraint files, or the orchestrator

Generally not in scope:

- Institution-specific content (belongs in a fork, not the upstream repo)
- Patient case material
- Scripts that embed specific clinical workflows — keep workflows abstract

## Testing a change

The agents are Markdown-defined prompts, not code. To verify a change:

1. Run a full cascade (`@template` → `@navigate` → `@synthesize` → `@architect` → `@calibrate` → `@architect`) against a test topic in a populated local knowledge base.
2. Confirm that the Pre-Flight Check still validates authors and COI correctly.
3. Confirm that the expected deliverables are written to `artifacts/active-documents/[topic-slug]/`.
4. Confirm that `[CONSTRAINT VIOLATION]` warnings fire when you deliberately break a rule (e.g., add an author not in `context/co-authors.md`).

## Style

- Use Markdown tables for structured data.
- Use `kebab-case` for filenames.
- Use `[BRACKETED_TOKEN]` for placeholders.
- Emoji labels (`✅`, `⚠️`, `🛑`, `⚡`, `❓`) are load-bearing semantic markers — preserve them when editing existing text.
- No emojis in new prose or code unless they carry semantic meaning.

## Reporting a security or privacy issue

If you discover that identifying content has been committed to this repository, open an issue tagged `security` immediately, or contact the maintainers privately. Do not reference the specific content in a public issue.
