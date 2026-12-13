# Before/after GIFs for charmbracelet/crush#4596

Embedded in the description of <https://github.com/charmbracelet/crush/pull/4596>.
Each GIF is 10 s at 25 fps, 1266x718, a 120x32 terminal.

| File                        | Build                                             | Header in the last frame                                                        |
| --------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------- |
| `before.gif`                | `main@6aa202d6c401`, the PR's parent              | `✓ Create Subagent → Sarah smoke (model=zai/glm-5.3-flash)`                     |
| `after.gif`                 | PR head `40dbd86d17eb`                            | `✓ Create Subagent → Carlos smoke (model=zai/glm-5.3-flash, effort=high)`       |
| `before-after-stacked.gif`  | both, one above the other, on one timeline        |                                                                                 |
| `before-v0.105.0.gif`       | release `v0.105.0`                                | `✓ Create Subagent → Valentina smoke (model=zai/glm-5.3-flash)`                 |

Prompt in every session: `Create a subagent labeled smoke on zai/glm-5.3-flash
with reasoning high. It only replies OK. Then reply done.` The main model was
`zai/glm-5.4` with effort high. Every dispatch recorded `"reasoning":"high"`
and `"run_model":"zai/glm-5.3-flash"` in its result metadata.

The GIFs are replays, not live captures. tmux recorded each session's terminal
output as a timestamped byte stream, and VHS 0.12.1 replayed it on a
per-phase timeline: typing plays at its recorded speed, and the waits for the
model (150 s in `before`, 56 s in `after`) play as two seconds each. The build
label is stamped into the landing screen (`PR #4596`, `main@6aa202d6`).
