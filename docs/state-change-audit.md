# State-change audit (2026-11-28)

A code read against the rule set "State changes without glitches or side effects" (claude-md-state-changes.md): every visible state change happens as specified, nothing in a wrong state for even a frame, no hitch at a change. WaterAA has no UI and no toggle: it swaps the water's mirroring pixel shaders for calmed twins. Only that switch was checked. Nothing was built or run.

| # | Transition | Rule | What happens | Evidence | Label | Suggested fix |
|---|---|---|---|---|---|---|
| 1 | Water shaders released and made again during a session | The visible state stays as specified | A twin is dropped only when a new shader is created at the same address. Twins of shaders the game released at addresses never used again stay in the 32 slots. Once the slots are full, every further water shader is drawn as the game has it: the reflection's wobble comes back. | `src/Setup.cpp:49-58`, `:81-88`, `:120-128` | derived; guessed (that the game releases and recreates water shaders during a session) | Drop a twin when its original is released (hook `Release` or check the twin's original with `GetFunction` on reuse), or free the oldest twin when the slots are full. |
| 2 | The shader table fills (about 3072 shaders seen) | No hitch at a change | The table is emptied and every water shader is classed again at its next `SetPixelShader`, each with a new `CreatePixelShader` inside the frame. | `src/ShaderClasses.h:47-50`; `src/Setup.cpp:130-138` | derived; guessed (that a session reaches that many shaders) | Keep the twins' entries when the table is emptied. |

Mapped to the rule file's principles: 1 P4 (the calm look lost without a decision); 2 P2 (work done in the visible frame).

Not verified: nothing was run. A log line per twin made and per twin refused over a long session (both already logged) would show whether 1 or 2 happens in play. None of the rule file's mandatory checks were made: no stress run (low frame rate, reload, key spam, abort midway) and no per-frame state log or frame-by-frame test; until they are, every finding stays open.
