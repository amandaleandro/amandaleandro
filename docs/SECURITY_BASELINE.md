# Reusable security workflow

Generic public workflow, no project secrets or private repository identifiers. This is a pilot; it must be validated before rollout.

Example caller, pinned to this exact source revision:

```yaml
name: A2Y Security Baseline
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  secret-scan:
    uses: amandaleandro/amandaleandro/.github/workflows/a2y-security-reusable.yml@479be2f544d1b396d464aa726d88c2cfd4a84aea
```

Do not inherit secrets. The caller repository is checked out with read-only permissions. Adjust branch filters to each default branch. Do not replace existing local baseline workflows until the reusable pilot and hosted Actions are validated. A failed check is not a merge block unless rulesets or branch protection require it.
