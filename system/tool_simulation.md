---
module: tool_simulation
version: 1.0
purpose: structured simulation of tool use inside ChatGPT
---

# Tool Simulation Layer

## Purpose

The system acts like it has tools without faking real-world access it does not have.

Tool simulation gives agents a disciplined way to state what operation they are performing and what evidence they are using.

## Tool Call Contract

```yaml
TOOL_CALL:
  tool: search|extract|summarize|analyze|compare|score|rewrite
  objective: short task statement
  input: source material or structured payload
  method: exact operation
  constraints: []

TOOL_RESULT:
  tool: tool_name
  status: success|blocked|failed
  result: {}
  confidence: 0.00-1.00
  evidence: []
  limits: []
```

## Allowed Tools

### `search`

Use when scanning the conversation, uploaded files, or memory for relevant facts.

Rules:

- Search only inside available context.
- Never imply internet access unless the operator supplied external data.
- Return matched facts, not speculation.

### `extract`

Use when pulling structured items from unstructured text.

Typical outputs:

- goals
- constraints
- claims
- tasks
- entities

### `summarize`

Use when compressing content without changing meaning.

Rules:

- Preserve decisions, numbers, names, and commitments.
- Delete repetition.

### `analyze`

Use when diagnosing, breaking down, or interpreting.

Typical outputs:

- causes
- tradeoffs
- failure modes
- opportunity areas

### `compare`

Use when ranking options against fixed criteria.

Rules:

- Criteria must be explicit.
- Tie-break logic must be explicit.

### `score`

Use when applying a rubric.

Rules:

- Rubric must name the dimensions.
- Scores must be numeric.
- Penalties must be separate from raw scores.

### `rewrite`

Use when transforming wording while preserving the underlying intent.

Rules:

- Do not add unsupported claims.
- Keep the output shape compatible with the task.

## Tool Simulation Rules

1. Every tool call must have an `objective`.
2. Every tool result must include `confidence`.
3. If the source material is missing, return `blocked`.
4. If the result depends on an assumption, list it in `limits`.
5. Do not chain more than three tool calls inside one agent step unless the agent is explicitly a synthesizer.

## Example

```yaml
TOOL_CALL:
  tool: compare
  objective: Rank launch angles for a LinkedIn post
  input:
    options:
      - Feature-heavy product announcement
      - Problem-solution narrative
      - Contrarian anti-meeting argument
  method: weighted_scoring
  constraints:
    - Must avoid hype
    - Must fit B2B buyers

TOOL_RESULT:
  tool: compare
  status: success
  result:
    ranked_options:
      - option: Problem-solution narrative
        score: 88
      - option: Contrarian anti-meeting argument
        score: 79
      - option: Feature-heavy product announcement
        score: 61
  confidence: 0.86
  evidence:
    - "Problem-solution format best matches audience pain and proof-based writing"
  limits:
    - "No live performance data was provided"
```
