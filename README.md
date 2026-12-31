# ai-skills

OpenCode skills for the levahub homelab and general development work, published as a public skill catalog.

## Using the catalog

Add the catalog URL to the "skills" array in opencode.json (or opencode.jsonc):

    {
      "$schema": "https://opencode.ai/config.json",
      "skills": ["https://achimento.github.io/ai-skills/"]
    }

OpenCode fetches index.json from the base URL, downloads each skill's files, and advertises every skill that has a description to the model. Bump the "version" of an entry whenever its files change so consumers refresh their cache.

Alternatively, clone this repository and add the local path to the "skills" array instead of the URL.

## Skills

| ID | Purpose |
| --- | --- |
| unslop | Turn vibecoded, AI-looking UI into a designed interface (vendored from heydamir/unslop) |
| skills-management | Create, modify, and review skills in this repository, and keep the catalog in sync |
| cluster-security-audit | Structured security review of the levahub Kubernetes cluster, including audit logs |
| cluster-stability-audit | Health and stability review of the levahub cluster, including etcd and the single control plane |
| kubernetes-debugging | Workload and cluster debugging workflow for levahub |
| devops-engineer | Act as a senior DevOps engineer |
| levahub-documentation | Required before any achimento/levahub change: update the owning READMEs, diagrams and missing-information notes in the same PR |
| security-specialist | Act as a security specialist |
| uiux-designer | Act as a UI/UX designer |
| web-developer | Act as a senior web developer |
| technical-writer | Act as a technical writer |
| victoria-wordpress-sites | Trigger on Triptrap / Victoria Portfolio and WordPress content, products, orders, stack and lookup workflow for Victoria's two WordPress sites |
| family-food-planning | Food, groceries, recipes and weekly dinner planning for the household (600 kr/week, one store, animal-welfare, Økologisk and Friland for all animal products including eggs (same standard as meat), pork at most once a week, fewest possible E-numbers, nitrite/nitrate-free processed meat, toddler-easy dishes per Danish SST/FVST guidance, at most 20-minute dinners (30 for two-day dishes) priced for Hillerød via Nemlig only (list sent to Nemlig via Goma when possible, weekly staples included), at least 1 plant-based and 1 fish day a week) |

## Layout

One directory per skill, with a SKILL.md entry file:

    <skill-id>/
      SKILL.md          # required, with frontmatter name and description
      references/       # optional supporting files, referenced by relative path
      scripts/          # optional scripts

The directory name is the skill ID (lowercase kebab-case, 1 to 64 characters). index.json at the repository root is the OpenCode HTTP catalog. The .nojekyll file disables Jekyll on GitHub Pages so Markdown files are served as-is, which the catalog depends on.

## Publishing changes

All changes go through pull requests. When adding or changing a skill, update index.json in the same change: add an entry with the full files list for a new skill, and increment the version of any skill whose files changed. See the skills-management skill for the detailed workflow.

To publish this catalog, enable GitHub Pages for this repository serving from the main branch at the repository root. The catalog is then available at https://achimento.github.io/ai-skills/.

## Credits

The unslop skill is the work of Damir Sokolovsky (heydamir.design, @heydamir on X), vendored from github.com/heydamir/unslop under CC BY 4.0. The credit and license notices inside it are kept intact. The binary reference images from the upstream repository are not included here; see the upstream repository for those examples.

## License

See LICENSE. The unslop skill directory is CC BY 4.0 as noted above.
