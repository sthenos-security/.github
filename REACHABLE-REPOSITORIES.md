# REACHABLE repository grid (public)

Canonical map of **public** Sthenos Security REACHABLE surfaces.
**Do not duplicate this table into every toolkit** — link here instead.

Shared customer product id (GitHub Marketplace + GitLab Catalog):

**`reachable-risk-exposure-reduction`**

- GitHub: https://github.com/marketplace/actions/reachable-risk-exposure-reduction
- GitLab: https://gitlab.com/explore/catalog/sthenos-security-public/reachable-risk-exposure-reduction

Early access (beta). AI SAST/SCA with reachability and exploitability proof.
Proposes reviewable fix PRs/MRs; you merge.

---

## How to read this

| Layer | What it is | Show on website? |
|-------|------------|------------------|
| **Storefront** | Marketplace / Catalog install | **Yes** — primary CTAs only |
| **Toolkit** | CI implementation behind the storefront | Advanced / optional |
| **Demo / fixtures** | Public proof or sandbox | Optional practice only |
| **Distro** | Public packages | Product download path |

Private product/lab repos are intentionally omitted from this public grid.

---

## Storefront (matched product id)

| Function | Surface | Host |
|----------|---------|------|
| GitHub Marketplace listing | [REACHABLE Risk Exposure Reduction](https://github.com/marketplace/actions/reachable-risk-exposure-reduction) | GitHub Marketplace |
| GitHub Marketplace repo | [`reach-testbed-github-marketplace`](https://github.com/sthenos-security/reach-testbed-github-marketplace) | GitHub |
| GitLab Catalog listing | [REACHABLE Risk Exposure Reduction](https://gitlab.com/explore/catalog/sthenos-security-public/reachable-risk-exposure-reduction) | GitLab Catalog |
| GitLab Catalog repo | [`reachable-risk-exposure-reduction`](https://gitlab.com/sthenos-security-public/reachable-risk-exposure-reduction) | GitLab |

---

## CI toolkits

| Function | Repo | Host | Peer |
|----------|------|------|------|
| GitHub Actions toolkit | [`reach-ci-github`](https://github.com/sthenos-security/reach-ci-github) | GitHub | ↔ `reach-ci-gitlab` |
| GitLab CI toolkit | [`reach-ci-gitlab`](https://gitlab.com/sthenos-security-public/reach-ci-gitlab) | GitLab | ↔ `reach-ci-github` |

---

## Public demos / fixtures

| Function | Repo | Host | Peer |
|----------|------|------|------|
| GitHub Go demo | [`reach-testbed-github-go`](https://github.com/sthenos-security/reach-testbed-github-go) | GitHub | ↔ `reach-testbed-gitlab-go` |
| GitLab Go demo | [`reach-testbed-gitlab-go`](https://gitlab.com/sthenos-security-public/reach-testbed-gitlab-go) | GitLab | ↔ `reach-testbed-github-go` |
| Workflow-security fixtures | [`reach-workflow-security-testbed`](https://github.com/sthenos-security/reach-workflow-security-testbed) | GitHub | — |
| Agent plugin marketplace | [`reachable-agent-plugin-installer`](https://github.com/sthenos-security/reachable-agent-plugin-installer) | GitHub | — |
| MCP registry data | [`mcp-registry`](https://github.com/sthenos-security/mcp-registry) | GitHub | — |
| Public throwdown mirror | [`reach-vibe-throwdown-public`](https://github.com/sthenos-security/reach-vibe-throwdown-public) | GitHub | — |
| Public vibe front door | [`reach-vibe-demo`](https://github.com/sthenos-security/reach-vibe-demo) | GitHub | — |
| Org profile (this grid) | [`.github`](https://github.com/sthenos-security/.github) | GitHub | — |

---

## Public distribution

| Function | Surface | Host |
|----------|---------|------|
| Package distro | [`reach-dist`](https://github.com/sthenos-security/reach-dist) | GitHub |
| Website / docs | [sthenosec.com](https://sthenosec.com/) | web |

---

## Symmetry (CI only)

```text
                 GitHub                                      GitLab
Storefront       Marketplace action                          Catalog component
  product id     reachable-risk-exposure-reduction           reachable-risk-exposure-reduction
Storefront repo  reach-testbed-github-marketplace            reachable-risk-exposure-reduction
Toolkit          reach-ci-github                             reach-ci-gitlab
Public demo      reach-testbed-github-go                     reach-testbed-gitlab-go
```

```text
Customer finds you  →  Marketplace / Catalog  (website: these two only)
        ↓
Storefront repo
        ↓
Toolkit (advanced)
        ↓
Optional demo (*-go)
        ↓
Packages / site (reach-dist, sthenosec.com)
```

---

## Website rule

On the public CI/CD page:

1. GitHub Marketplace  
2. GitLab Catalog  

Toolkits and demos stay advanced/optional — not peer CTAs.

---

## Maintenance

- Update **this file** when adding/renaming/archiving a **public** REACHABLE surface.
- Toolkit and Marketplace docs should **link here**, not fork the full grid.
- Last aligned: 2026-09-11 (Catalog product id matched Marketplace; public-only grid).
