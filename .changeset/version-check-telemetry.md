---
"@fission-ai/openspec": patch
---

### Bug Fixes

- `openspec version --check` is no longer skipped when telemetry is disabled (such as via `OPENSPEC_TELEMETRY=0`, `DO_NOT_TRACK=1`, or `telemetry.enabled: false`). Explicit version checks now run when requested and are skipped only by `OPENSPEC_NO_UPDATE_CHECK` or rejected non-HTTPS registries, while background update checks during `openspec update` continue to honor telemetry and CI opt-outs.
