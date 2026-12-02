---
"@fission-ai/openspec": patch
---

Made the spec-driven proposal's capability research procedural: the agent must now check every capability returned by `openspec list --specs` for semantic overlap with the change and record an affected/not-affected verdict for each in the proposal, instead of relying on a soft "research existing specs" directive that could miss cross-capability contract overlap. See #2292.
