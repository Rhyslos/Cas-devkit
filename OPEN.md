# Open questions

Questions the devkit's design still needs answered, each with Claude's recommendation. The project lead decides; once a question is answered, it moves into [DECISIONS.md](DECISIONS.md) and leaves this file.

## Already answered by Cas itself

- **Parts get their starting values in `init { }`** (Cas's decision 118).
- **`await` gives back what an `async` method returns** (built in Cas 0.7).
- **An assembly can build on a module with `like`** (built in Cas 0.4).
- **The devkit can reach the layer underneath through a host's library,** with its methods filled in by the host (Cas's rulebook section 18, decision 144). The devkit uses it for its small `"app"` library (decision 15).

## Still to decide

Nothing right now. New questions are added here as building raises them.

## Waiting on the engine

- **Networking** (decision 21): the engine is building networking as a library. The devkit gets a copy when it's done.
