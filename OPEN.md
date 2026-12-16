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
| 1 | **How should Cas make websites?** The devkit draws every part itself (decision 7), which suits apps, but websites need real HTML: text search engines can read, links, and screen readers. Three ways were weighed: (a) a site builder, a Cas program run on your computer that writes plain HTML and CSS files to upload; (b) Cas in the browser through WebAssembly, with a library that makes and changes real HTML; (c) a second translator turning Cas into JavaScript. | (a) first, as a separate library after the Windows devkit (after 0.8). It's the cheapest, the best for search engines, and needs no Cas in the browser; the devkit's styles can become CSS. (b) later, for interactive pages. Not (c): it means keeping a second translator matching the first forever, about the work of building Cas again, and it still needs the same HTML library. |

## Waiting on Cas

- **The rename** (decision 16): Veer is becoming Cas, and its repo is already called Cas, but its rulebook still says Veer (0.34). Once Cas's own rename lands, the devkit takes its new names exactly (the command, the file ending, the words), and becomes the Cas Devkit, imported as `"cas-devkit"`.

- **Plain values first, then named ones** (decision 9) hasn't been filed in Veer's own repo yet: this session couldn't get write access to it. Veer 0.34 still says a call names all its values or none.
