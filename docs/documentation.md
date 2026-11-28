# Documentation Guide

Docs describe the present state, not the path taken to reach it. Keep a sentence only if it helps a reader understand, use, maintain or operate the system today. When in doubt, omit.

## Leave out

| Leave out | Signals to search for |
|---|---|
| Conversation leakage | "as discussed", "you asked", "the user wants" |
| Change narration | "previously", "now uses", "no longer", "we switched", "originally", "updated to" |
| Time anchors | "as of", "currently", "recently", calendar dates |
| Decision stories | "we decided", "after considering", "we chose X over Y" |
| Session recaps | "Summary of changes", "What was done" |
| Filler and hedging | "it is important to note", "basically", "should probably", "generally" |
| Marketing tone | "powerful", "seamless", "robust", "easy" |

- **Rationale:** include a "why" only as a present-tense constraint that prevents breakage. Good: "Pin `libfoo` to 2.x; 3.x drops the streaming API this service uses." Bad: "We tried 3.x but it broke streaming, so we went back."
- **Rejected options:** state one only as a prohibition, and only where a reader would otherwise pick it ("Use pnpm, not npm."). Never explain the history behind it.
- **Code comments:** describe what the code does or must not break. Never write "changed to fix X".
- **History** belongs only in `CHANGELOG.md`, commit messages and PR descriptions.
- **Override:** anything in this section may be included when the user explicitly asks for it (for example a decision record, kept in `docs/decisions/`).

### Example: option A replaced by option B

Bad:
> We planned to use SQLite, but after discussing concurrency we switched to PostgreSQL. The app now uses PostgreSQL.

Good:
> The app stores data in PostgreSQL. Workers write concurrently, so the database must support concurrent writers.

## Put in

Cover these across the project, each once, only where they apply:

- What the project is, stated concisely.
- Copy-pasteable commands to set up, build, run, test and deploy.
- Configuration: names and meaning; link to where defaults are defined.
- Architecture: one line per component stating its responsibility.
- Interfaces: contracts not visible from a single file.
- Business rules.
- Constraints, pitfalls and conventions the reader must follow.

Skip implementation detail the code already shows.

## Where docs go

| Content | Location |
|---|---|
| Overview, quick start | `README.md` |
| Cross-cutting rules, commands, doc index | `CLAUDE.md` at the project root |
| Topic guides, including topic-specific pitfalls | `docs/<topic>.md`, linked from `CLAUDE.md` |
| Known limitations | The topic doc they belong to, stated as present fact |
| Plans and TODOs | The issue tracker, not the docs |
| API behavior | Docstrings next to the code |

- Each fact has one owning file; elsewhere, link to it. The owner is the location the table assigns, or the most specific `docs/<topic>.md` if none fits.
- Extend an existing file before creating a new one.
- Do not copy values that live in code or config unless the doc is their source. Link to them, `--help` or upstream docs instead.
- Keep `CLAUDE.md` under about 150 lines. Index every other doc with a one-line description, so a reader opens only the file it needs.
- Give each file one topic and state it in the first line.

## Editing

- When a decision changes, rewrite the affected text as if the new state had always been true.
- Delete stale content. Do not append corrections or "update" notes.
- Search the whole repo for every mention of the changed fact. Keep it in the owning file and replace other copies with links.
- Remove links and examples that point to things that no longer exist.
- When a file grows long, cut detail or split it by topic. Do not add summary sections.

## Style

- Lead with the key point. The first sentence of a section answers its heading.
- Use the imperative for instructions. Prefer tables, lists and commands over paragraphs.
- Write steps an agent can follow cold: exact commands, paths and expected results.
- Use one term per concept. Do not alternate synonyms.
- Imperative means required. Label optional rules "Optional:".

## Secrets

Never write secrets or personal details. Say where the value lives ("set `API_KEY` in `.env`") and use placeholders like `<your-token>` in examples.

## Before saving

- Search your text for the signal words above. Rewrite each hit unless it states present fact or falls under Override.
- Delete every sentence that fails the purpose test at the top.
