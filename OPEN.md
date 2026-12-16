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
| 1 | **How is the Kit brought in: from the host, or as a library in the project?** Veer 0.25 added libraries copied into a project's `libraries` folder, and its own example is `import Button, Window from "veer-kit";`. Decision 12 has the Kit given by its host, as `"app"`. | Both, split by what each does best. The parts, styles and everything written in Veer go in a library, `"veer-kit"`: plain Veer that people can read, and the same in every app. The host gives only the small layer underneath (windows, drawing, sound, dialogs) as `"app"`, which only the library imports. Apps write `import Button, Window from "veer-kit";`. |

## Waiting on Veer

- **Plain values first, then named ones** (decision 9) hasn't been filed in Veer's own repo yet: this session couldn't get write access to it. Veer 0.32 still says a call names all its values or none.
