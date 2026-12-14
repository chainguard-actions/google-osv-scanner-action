<!-- markdownlint-disable -->

# Hardening Report: google--osv-scanner-action--osv-scanner-action/v2.7.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google--osv-scanner-action--osv-scanner-action/v2.7.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a tag that can be changed, not to a SHA digest: `image: "docker://ghcr.io/google/osv-scanner-action:v2.7.0"`. Anyone who can re-push that tag can change the image that runs. Pin it to a digest, for example `docker://ghcr.io/google/osv-scanner-action@sha256:<digest> # v2.7.0`.

Locations:

- `action.yml:27`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/google/osv-scanner-action:v2.7.0@sha256:d54770fe0b09493894e76a02aaed9f51a0513fa57c5186452a755d257b0068a6, keeping the docker:// scheme and the tag inline. The digest came from looking it up in the registry. Args left unchanged (Docker argv, not injectable).

