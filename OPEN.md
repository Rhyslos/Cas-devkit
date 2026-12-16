# Open questions

Questions the App Kit's design still needs answered, each with Claude's recommendation. The project lead decides; once a question is answered, it moves into [DECISIONS.md](DECISIONS.md) and leaves this file.

## Already answered by Veer itself

- **Parts get their starting values in `init { }`** (Veer's decision 118).
- **`await` gives back what an `async` method returns** (built in Veer 0.7).
- **An assembly can build on a module with `like`** (built in Veer 0.4).
- **The Kit reaches the layer underneath as a host's library,** imported as `"app"`, with its methods filled in by the host (Veer's rulebook section 18, decision 144).

## Still to decide

| # | Question | Recommendation |
| --- | --- | --- |
| 1 | **Is networking still part of the devkit** (decision 12), or its own library that apps and games share? Under review: the project lead is checking what Cas already has. As of Veer 0.34, Cas's rulebook, changelog and open questions have no networking at all (no servers, internet or connections). | Decide once the check is done. If games are to get servers (decision 19's idea), one shared library would let a game and its server use the same code. |

## Waiting on Cas

- **The rename** (decision 16): Veer is becoming Cas, and its repo is already called Cas, but its rulebook still says Veer (0.34). Once Cas's own rename lands, the devkit takes its new names exactly (the command, the file ending, the words), and becomes the Cas Devkit, imported as `"cas-devkit"`.
