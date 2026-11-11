<!-- markdownlint-disable -->

# Hardening Report: google--osv-scanner-action/v2.7.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google--osv-scanner-action/v2.7.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: image: "docker://ghcr.io/google/osv-scanner-action:v2.7.1". Pin it to ghcr.io/google/osv-scanner-action@sha256:<digest> # v2.7.1.

Locations:

- `osv-scanner-action/action.yml:27`

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: image: "docker://ghcr.io/google/osv-scanner-action:v2.7.1". Pin it to ghcr.io/google/osv-scanner-action@sha256:<digest> # v2.7.1.

Locations:

- `osv-reporter-action/action.yml:25`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned the image in osv-scanner-action/action.yml and osv-reporter-action/action.yml to docker://ghcr.io/google/osv-scanner-action:v2.7.1@sha256:3fa25659351c9a5527b30d73b6f3c2ee0bcac106d6220948211d87379d08f243. The docker:// prefix and the v2.7.1 tag are still in the reference. The args are unchanged.

