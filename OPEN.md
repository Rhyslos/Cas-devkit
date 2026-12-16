# Open questions

Questions the App Kit's design still needs answered, each with Claude's recommendation. The project lead decides; once a question is answered, it moves into [DECISIONS.md](DECISIONS.md) and leaves this file.

## Already answered by Veer itself

- **Parts get their starting values in `init { }`** (Veer's decision 118).
- **`await` gives back what an `async` method returns** (built in Veer 0.7).
- **An assembly can build on a module with `like`** (built in Veer 0.4).
- **The Kit reaches the layer underneath as a host's library,** imported as `"app"`, with its methods filled in by the host (Veer's rulebook section 18, decision 144).

## Still to decide

Nothing right now. New questions are added here as building raises them.

## Waiting on Cas

- **The rename** (decision 16): Veer is becoming Cas, and its repo is already called Cas, but its rulebook still says Veer (0.34). Once Cas's own rename lands, the devkit takes its new names exactly (the command, the file ending, the words), and becomes the Cas Devkit, imported as `"cas-devkit"`.

- **Plain values first, then named ones** (decision 9) hasn't been filed in Veer's own repo yet: this session couldn't get write access to it. Veer 0.34 still says a call names all its values or none.
