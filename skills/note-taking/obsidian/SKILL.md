---
name: obsidian
description: Read, search, create, and edit notes in the Obsidian vault.
platforms: [linux, macos, windows]
---

# Obsidian Vault

Use this skill for filesystem-first Obsidian vault work: reading notes, listing notes, searching note files, creating notes, appending content, and adding wikilinks.

## Vault path

Use a known or resolved vault path before calling file tools.

The documented vault-path convention is the `OBSIDIAN_VAULT_PATH` environment variable, for example from `~/.hermes/.env`. If it is unset, use `~/Documents/Obsidian Vault`.

File tools do not expand shell variables. Do not pass paths containing `$OBSIDIAN_VAULT_PATH` to `read_file`, `write_file`, `patch`, or `search_files`; resolve the vault path first and pass a concrete absolute path. Vault paths may contain spaces, which is another reason to prefer file tools over shell commands.

If the vault path is unknown, `terminal` is acceptable for resolving `OBSIDIAN_VAULT_PATH` or checking whether the fallback path exists. Once the path is known, switch back to file tools.

## Initializing a Vault

When a user says "build my knowledge base into Obsidian", they often need the full stack: folder taxonomy, templates, seed notes, and a daily workflow. Do not stop at creating an empty folder—create a usable workspace.

### Folder structure

Design folders around the user's *use case*, not a generic template. For example, a job-search vault might use:

```
00-Inbox/
10-Career/Roles
10-Career/Applications
20-Companies/Target
20-Companies/Pipeline
30-Product/Frameworks
40-Skills/Courses
50-People/Recruiters
60-Resources/Articles
70-Journal/Daily
70-Journal/Weekly
80-Templates/
99-Archive/
```

Use `execute_code` with `os.makedirs(..., exist_ok=True)` to create the tree, then `write_file` per template/seed note.

### Templates

Create 5–8 templates in `80-Templates/` that match the user's workflow. Good defaults include: `Job Listing`, `Company Dossier`, `Interview Prep`, `Interview Log`, `Networking Touch`, `Weekly Review`, `Skill Note`, `Daily Log`. Use Obsidian frontmatter and `[[wikilinks]]` for cross-referencing.

### Seed content

Populate 3–5 day-one useful notes so the vault is immediately actionable (e.g., `Target Company List`, `Job Sources`, `Knowledge Map`, `Story Bank`, `Pipeline Tracker`).

### Workflow brief

Give the user a 4-step daily workflow (Capture → Process → Link → Review) so they know how to maintain it.

## Bootstrapping a new vault

When the user says "build a knowledge base" or "set up an Obsidian vault", provide a complete vault — not just a top-level overview. Deliver:
- **Folder structure** (PARA-inspired or task-specific)
- **Template notes** in a `80-Templates/` (or `Templates/`) folder
- **Seed notes** with real content they can use day 1
- **Setup instructions** (plugins, environment path)

Use `write_file` to create notes directly in the vault. Create parent folders first if needed. Build templates with YAML frontmatter and wikilink placeholders.

## Read a note

Use `read_file` with the resolved absolute path to the note. Prefer this over `cat` because it provides line numbers and pagination.

## List notes

Use `search_files` with `target: "files"` and the resolved vault path. Prefer this over `find` or `ls`.

- To list all markdown notes, use `pattern: "*.md"` under the vault path.
- To list a subfolder, search under that subfolder's absolute path.

## Search

Use `search_files` for both filename and content searches. Prefer this over `grep`, `find`, or `ls`.

- For filenames, use `search_files` with `target: "files"` and a filename `pattern`.
- For note contents, use `search_files` with `target: "content"`, the content regex as `pattern`, and `file_glob: "*.md"` when you want to restrict matches to markdown notes.

## Create a note

Use `write_file` with the resolved absolute path and the full markdown content. Prefer this over shell heredocs or `echo` because it avoids shell quoting issues and returns structured results.

## Append to a note

Prefer a native file-tool workflow when it is not awkward:

- Read the target note with `read_file`.
- Use `patch` for an anchored append when there is stable context, such as adding a section after an existing heading or appending before a known trailing block.
- Use `write_file` when rewriting the whole note is clearer than constructing a fragile patch.

For an anchored append with `patch`, replace the anchor with the anchor plus the new content.

For a simple append with no stable context, `terminal` is acceptable if it is the clearest safe option.

## Targeted edits

Use `patch` for focused note changes when the current content gives you stable context. Prefer this over shell text rewriting.

## Wikilinks

Obsidian links notes with `[[Note Name]]` syntax. When creating notes, use these to link related content.
