# Notes for Claude sessions

This repository designs and builds the Cas Devkit, a library for making desktop apps in [Cas](https://github.com/Rhyslos/Cas), with the project lead (Rhyslos), who isn't a programmer. Read README.md, DESIGN.md, OPEN.md, ROADMAP.md and DECISIONS.md before any work, and Cas's own RULEBOOK.md for the language.

Cas was called Veer until its 0.35, and this devkit was the Veer App Kit until decision 22. Older decisions keep the names they were written under (see the note at the top of DECISIONS.md).

## The ground rules

- **The devkit is a library, never part of the language.** It adds modules, states, data blocks and events, and never adds words to Cas (decisions 2 and 3). Apps import it as `"cas-devkit"`, a library in the project's `libraries` folder; underneath, the host gives a small `"app"` library that only the devkit imports (Cas's rulebook section 18, decision 15). A change the devkit needs from Cas is proposed in Cas's own OPEN.md, not worked around here.
- **Built from Cas's own ideas:** screens are assemblies, parts are modules, clicks are events, and looks are `Style`s, from style sheets or Tailwind-like names inside a module (decision 18). Someone who knows Cas for games should already know most of the devkit.
- **The project lead decides; Claude fills gaps.** A gap goes into OPEN.md as a question with a recommendation, and to the project lead as a question to click, one per choice. Nothing goes into DESIGN.md as decided until it's answered.
- **Mistakes are Cas's best feature.** Every error message the devkit gives says what's wrong in plain words, names the line and the thing, and shows how to write it right.
- **Be honest.** When an idea of the project lead's is weak, or clashes with Cas's rules, say so first and say why.

## Working

- Every decision gets a line in DECISIONS.md (date, decision, reason) in the same change that puts it in DESIGN.md, and its question leaves OPEN.md.
- One change per pull request, never straight to `main`. Merge it yourself once it's ready.
- Plain words in everything, for someone who isn't a programmer.
- Commits end with the session's attribution lines.
