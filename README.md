# Veer Kit

The Veer App Kit lets programs written in [Veer](https://github.com/Rhyslos/Veer) open windows, show screens, draw, and play sound: everything a desktop app needs, starting with Windows.

Veer itself stays small and made for games. Apps get what they need from this library on the side, brought in with `import`, so the language never grows to fit them.

```
import Window, Label from "veer-kit";

Window main: new Window { title: "Hello", size: [320, 120] };
main.show(new Label { text: "Hello from Veer" });
end
```

## Where it stands

**Being designed.** Nothing is built yet. The first design is in [DESIGN.md](DESIGN.md), and the questions still to answer are in [OPEN.md](OPEN.md).

## What's here

| File | What it holds |
| --- | --- |
| [DESIGN.md](DESIGN.md) | The design so far: windows, parts, drawing, text editing, sound, networking, and the layer underneath. |
| [OPEN.md](OPEN.md) | Questions still to decide, each with a recommendation. |
| [ROADMAP.md](ROADMAP.md) | The order the Kit is built in, one version per step. |
| [DECISIONS.md](DECISIONS.md) | Every decision, each with its date and reason. |
| [CLAUDE.md](CLAUDE.md) | Working notes for Claude sessions. |
| [LICENSE](LICENSE) | The MIT licence. |

## Licence

The App Kit is open source under the [MIT licence](LICENSE), the same as Veer: anyone may use, change, share and sell it, as long as the copyright notice comes along with the Kit's own code.

**Apps made with the Kit belong to whoever made them,** under any licence they like, paid or free, open or closed.
