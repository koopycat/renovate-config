# renovate-config

Shared Renovate preset: few PRs, none of them fresh, majors on request, security fixes at once.

## Use it

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>koopycat/renovate-config"]
}
```

Install the [Renovate GitHub app](https://github.com/apps/renovate) on the repo and enable Dependabot alerts (Renovate reads them; leave Dependabot security updates off so the two bots do not open the same PR).

## What it does

| Update | Result |
|---|---|
| minor + patch | one grouped `routine` PR, after 7 days (patches 3) |
| major | no PR until ticked on the Dependency Dashboard, after 30 days |
| GitHub Actions | own `actions` PR, pinned to commit SHAs |
| image digests | one `digests` PR |
| security | PR at once, label `security`, GitHub alerts and OSV |
| lockfile | refreshed monthly |

Renovate can open PRs on any run, up to 10 at once. For Docker images on GHCR, LSCR, Quay and
Microsoft Container Registry, Renovate can lack a push timestamp. Check the release age manually
before merging those PRs, including grouped updates. Known timestamps still enforce the cooldown.

Built on `config:best-practices`; it opts out of `:pinDevDependencies` and the weekly lockfile PR. The dashboard also lists CVEs that have no fix yet. Tool versions in a Dockerfile `ENV`/`ARG` or a workflow `env:` are tracked when annotated with `# renovate: datasource=npm depName=pnpm` on the line above.

## Per repo: a local release-age guard

Renovate hands its cooldown to the package manager only for npm. A lockfile refresh can otherwise pull a transitive version published yesterday, so every repo sets the manager's own guard:

| Stack | Setting |
|---|---|
| pnpm >= 10.16 | `minimumReleaseAge` in `pnpm-workspace.yaml` (minutes); Renovate adds `minimumReleaseAgeExclude` entries for security updates itself |
| uv | `[tool.uv] exclude-newer = "7 days"` |
| Cargo, Go | none known: the Renovate cooldown is the only guard |

## Per project

Add rules after the `extends`, for example a separate PR for risky libraries:

```json
"packageRules": [
  { "matchPackageNames": ["prisma", "@prisma/**", "stripe"], "matchUpdateTypes": ["minor", "patch"], "groupName": "sensitive" }
]
```

Auto-merge is deliberately not part of the preset.
