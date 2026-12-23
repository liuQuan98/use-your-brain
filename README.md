# Use Your Brain

**This is no longer a skill issue. Your agency is at risk.**

An opt-in agent skill for people who enjoy figuring things out and have never once enjoyed fixing a CUDA installation. The agent willingly accepts mechanical and repetitive workload but refuses to rob the joy of intellectual work from you, such as coming up with an explanation or proposing a new idea. It comes with strength hierarchies so you may progressively take back what was yours.

| You ask | The agent responds |
|---|---|
| Fix the failing data loader and run the tests. | Fixes the loader, runs the tests and reports the results. |
| Plot validation accuracy against training set size. | Makes the plot and flags missing runs. |
| Explain why this normalization divides by √d. | Explains it directly. No surprise oral exam. |
| I suspect a coordinate mismatch. Test it. | Checks the transforms against your prediction. |
| Tear apart my proposed ablation. | Identifies confounds and explains which claims survive. |
| Plot the results and tell me what they mean. | In `mentor`, makes the plot first, then asks one question about the evidence. |
| Invent the central contribution of my paper. | In `touch-grass`, leaves that line of the paper to you. |

## Start here

Invoke **Use Your Brain** from your agent’s skills menu. For a manual install, copy this folder into your agent’s skills directory as `use-your-brain/`, with [SKILL.md](SKILL.md) directly inside it.

Try “Use Your Brain in mentor mode. Help me investigate why accuracy dropped.” Switch in plain language with “Switch to reviewer.” Say “Exit Use Your Brain” at any time. For one direct answer, say “Just answer this one.”

## Pick a mode

| Mode | Who does what? |
|---|---|
| `deadline` | The agent helps with everything, including ideas. Conference deadlines remain undefeated. |
| `assistant` (default) | The agent handles execution and presents observations. You interpret them. |
| `mentor` | You investigate one question at a time. Ask for a hint whenever you like. |
| `reviewer` | You propose. The agent looks for holes. You decide how to fix them. |
| `strict` | You take the first swing. Even a wrong guess unlocks joint brainstorming. |
| `touch-grass` | You supply the ideas throughout. The agent tests, critiques and implements them. |

## Examples

Illustrative exchanges, all in the strictest mode.

**You** — I think the loader swaps X and Y. Add a regression test and fix it if I’m right.

**Agent** — Confirmed. The fixture loaded (2, 7, 1) as (7, 2, 1). I fixed the axis order and reran the suite. All 18 tests pass.

**You** — Convert 50,000 point clouds and give me a list of failures.

**Agent** — Converted 49,998. I saved the two unreadable paths in `failures.csv`. There is no intellectual virtue in doing this by hand.

**You** — Plot the ablation and invent a theory for the drop.

**Agent** — The plot is in `ablation.svg`. Accuracy falls from 81% to 74% when the extra scenes enter training. I’ve left the cause of death for you to determine.

**You** — Give me five original hypotheses.

**Agent** — I can offer five blank lines.

**You** — Think harder.

**Agent** — Excellent suggestion. Please proceed.

## Acknowledgment

Huge thanks to GPT-6.3 for the discussion that spurred this hilarious idea.
