---
name: Skills Management
description: Create, modify, or review skills in the achimento/ai-skills repository and keep its OpenCode catalog in sync. Use whenever the user asks to add, change, remove, or inspect a skill, or asks how skills are structured, published, or versioned.
---

# Skills Management

All OpenCode skills live in the achimento/ai-skills repository on GitHub. Every change goes through a pull request.

## Repository layout

    ai-skills/
    ├── index.json              # OpenCode HTTP catalog
    ├── .nojekyll               # makes GitHub Pages serve files as-is
    ├── <skill-id>/
    │   ├── SKILL.md            # required entry file
    │   └── references/         # optional supporting files

A skill is one directory with a SKILL.md. The directory name is the skill ID: lowercase kebab-case, 1 to 64 characters, matching ^[a-z0-9]+(-[a-z0-9]+)*$. Keep the frontmatter name aligned with the directory.

## Frontmatter

    ---
    name: Human Readable Name
    description: One or two sentences describing exactly when to use this skill
    ---

The description is what the model sees when deciding to load the skill; without it the skill is never advertised. Describe the trigger situations, not the contents. Use metadata: { opencode: { autoinvoke: false } } to hide a skill from auto-discovery while keeping it loadable by ID.

## Workflow for changes

1. Inspect the current state with get_file_contents on achimento/ai-skills.
2. Create a new branch with create_branch. Never commit to main.
3. Add or edit skill files with push_files.
4. Update index.json in the same change:
   - New skill: add an entry with its name, version "1", and the full files list.
   - Changed skill: add any new files to files and increment version. OpenCode caches catalog downloads and only refreshes when the version changes.
5. Open a pull request with create_pull_request and summarize the change.

These writes require client confirmation. Confirm the owner, repository, and base branch before writing.

## Publishing

GitHub Pages serves the repository root at https://achimento.github.io/ai-skills/. The .nojekyll file at the root is required: without it Jekyll transforms Markdown files and breaks the catalog paths. OpenCode consumes the catalog by adding the URL to the skills array in its config:

    "skills": ["https://achimento.github.io/ai-skills/"]

The repository can also be consumed locally by cloning it and adding its path to the skills array instead of the URL.

## Writing a good skill

- One skill, one purpose. Split unrelated workflows.
- Write short imperative instructions: what to do, in what order, and when to stop and ask.
- Keep supporting files beside SKILL.md and reference them with relative paths.
- State the environment constraints the skill runs under, such as read-only access or required confirmations.
- The vendored unslop skill is CC BY 4.0 by Damir Sokolovsky. Keep its license and credit lines intact when modifying it.
