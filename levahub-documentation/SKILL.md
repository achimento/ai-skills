---
name: Levahub Documentation
description: MUST load before changing any file in achimento/levahub or opening a pull request there. Use it to find and update the owning READMEs, diagrams, external-resource pages and missing-information entries in the same change.
---

# Levahub documentation

Every pull request to <code>achimento/levahub</code> must update the documentation affected by its change. Documentation is part of the change, not a follow-up. This skill applies to Ansible, Kubernetes manifests, network configuration, external integrations and documentation-only work.

Also load <code>devops-engineer</code> for operational changes and <code>technical-writer</code> for the writing standard.

## Find the owning page

Start at <code>docs/README.md</code> and use these locations:

- Cluster roles, GitOps flow and entry points: <code>docs/architecture/README.md</code>.
- Addresses, DNS, TLS, Cilium, tailnet and public paths: <code>docs/networking/README.md</code>.
- Node capacity, platform or attached storage: <code>docs/hardware/README.md</code> and <code>docs/storage/README.md</code>.
- Host bootstrap: <code>ansible/README.md</code>.
- A namespace: its README in <code>k8s/infra/</code> or <code>k8s/services/</code>.
- An application in a multi-application namespace: its README next to the manifests. Do not create a duplicate application README in a single-application namespace.
- Cloudflare, Bitwarden, Tailscale, MikroTik, AI providers or related repositories: the matching page under <code>docs/external/</code>.
- A fact that cannot be verified: add a precise question to <code>docs/missing-information/README.md</code> instead of guessing.

## Decide what must change

Update a page when the change affects its stated purpose, design choices, implementation, dependencies, network path, storage, recovery, access or future plans. A change to one manifest can also affect the namespace page, networking diagram and external-resource page; follow the links.

Keep these rules:

- Record only facts verified in the repository, a read-only system observation or information supplied by the owner. State the source or link the authoritative manifest.
- Do not publish secret values, tokens, keys, recovery material or full provider configuration exports. Secret names and secret-resource references are allowed.
- Describe declared design, not live pod health or transient status. Monitoring owns health and usage.
- Do not duplicate full configuration or version tables. Link the source and summarize what matters.
- Update Mermaid diagrams when topology, routing, node roles or data flow changes. Use fenced diagrams supported by GitHub Markdown.
- Change design choices or future plans only when the change or owner supplies the reason. Do not invent rationale or roadmap items.
- Check that every relative link resolves and that a code fence is closed.

## Before opening the pull request

1. Update the owning READMEs and any affected diagrams in the same branch.
2. Re-read <code>docs/missing-information/README.md</code>; remove questions the change answered and add new ones it exposed.
3. Put the documentation impact in the pull request description. If no documentation change was needed, state why.
4. Never claim documentation is complete when a missing-information item still blocks it.
