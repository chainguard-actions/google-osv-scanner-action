<!-- markdownlint-disable -->

# Hardening Report: google--osv-scanner-action--osv-reporter-action/v2.7.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google--osv-scanner-action--osv-reporter-action/v2.7.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points runs.image at a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/google/osv-scanner-action:v2.7.0"`. Pin it by digest, e.g. ghcr.io/google/osv-scanner-action@sha256:<digest> # v2.7.0.

Locations:

- `action.yml:25`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/google/osv-scanner-action:v2.7.0@sha256:d54770fe0b09493894e76a02aaed9f51a0513fa57c5186452a755d257b0068a6, keeping the docker:// scheme and the tag inline. Docker args left unchanged.

