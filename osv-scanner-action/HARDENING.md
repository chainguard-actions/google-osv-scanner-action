<!-- markdownlint-disable -->

# Hardening Report: google--osv-scanner-action--osv-scanner-action/v2.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google--osv-scanner-action--osv-scanner-action/v2.8.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action pulls its image by a changeable tag, not an immutable SHA256 digest: `image: "docker://ghcr.io/google/osv-scanner-action:v2.8.0"`. If the tag is re-pointed to a different image, every user of the action runs that image. Pin it to a digest instead, e.g. `docker://ghcr.io/google/osv-scanner-action@sha256:<digest> # v2.8.0`.

Locations:

- `action.yml:27`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/google/osv-scanner-action:v2.8.0@sha256:eced84ac5c5c0556c38812adbeace2dce2d87ac0671b8732cd2b014465dd79f4, keeping the docker:// scheme and the tag inline. Args left unchanged.

