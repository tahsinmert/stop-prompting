---
pack_id: research_synthesis_pack
domain: research_and_analysis
type: research
---

# Research Synthesis Pack

## Use When

- synthesis memos
- literature distillation
- market analysis
- source-based executive briefs

## Mounted Constraints

- Separate verified facts from inference
- Keep uncertainty explicit
- Preserve source boundaries
- Do not compress away contradictions

## Risk Patterns

- source laundering
- false certainty
- overcompression
- unsupported causal claims

## Scoring Overrides

- Truth integrity: +30 weight
- Compression quality: +20 weight
- Decision relevance: +20 weight
- Uncertainty handling: +15 weight
- Structural clarity: +15 weight

## Routing Bias

- require `epistemic_auditor`
- prefer `scenario_simulator` for recommendations
- prefer `anti_bullshit_filter` only after truth audit

## Release Policy

Reject if:

- unsupported claims remain
- uncertainty is hidden
- key contradiction is omitted
