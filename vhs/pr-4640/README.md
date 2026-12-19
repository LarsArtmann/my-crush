# Permission-wait GIF for charmbracelet/crush#4640

One real session on the PR head (`72abee0c`, the build label in the header):
a bash call sits on the permission dialog while the status line counts
`2s` to `15s`, `enter` on `Allow` closes the line, and the finished call
shows no `took=`.

## Files

| File                      | What                                                    |
| ------------------------- | ------------------------------------------------------- |
| `permission-wait.gif`     | 35 s, 1266x718, terminal 120 columns by 32 rows, 25 fps |
| `permission-wait-10s.png` | still of the frame at 10 s of counted wait, full size   |

## How it was made

- The session ran on a `go build` of the PR head stamped
  `pr4640-72abee0c`, normal mode, one prompt (`mkdir -p wait-check-dir`
  through the bash tool), main model `zai/glm-5.4` at reasoning `low`.
  The permission prompt opened after 105 s of model-queue wait, the timer
  was allowed to count to 15 s, then the prompt was granted with `enter`.
- tmux `pipe-pane -O` recorded the pane output as a timestamped byte
  stream (120x32, truecolor); VHS 0.12.1 replayed it on a per-phase
  timeline. The counted wait plays at about real speed (15.5 s of source
  in 14 s of GIF); the startup, the queue wait and the reply stream are
  compressed, and the final frame is held. It is a replay of the exact
  output of a real session, not a live capture.
- Frame hygiene: the update check pointed at a closed proxy port, an empty
  `CRUSH_SKILLS_DIR`, an empty `AGENTS.md` in the run directory, and a
  run-directory `crush.json` pinning the main model. Cost: about $0.06.

## Caveats

- Frames show this machine's configuration: the owner's bash hooks fire
  above the call line when the permission is granted, the sidebar carries
  the run directory and the picker state, and the status bar reads
  `NORMAL` (the permission prompt only opens there).
