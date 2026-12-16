# Roadmap

The order the App Kit is built in, one version per step, as Veer does it. Each version is small enough to finish and try before the next starts. The order can change; what each part contains is in [DESIGN.md](DESIGN.md).

## Before building

**Nothing blocks building.** The layer underneath (decision 7) and the sound library (decision 14) are decided. The rest can be decided along the way.

## Versions

| Version | Name | What it brings |
| --- | --- | --- |
| 0.1 | A window opens | The Rust host around Veer, its small `"app"` library, the `"veer-kit"` library with `Window`, and `veer run` showing an empty window that closes properly. |
| 0.2 | Parts and layout | `Label`, `Button`, `TextBox`, `CheckBox`, `Slider`, `Column` and `Row`, with clicks arriving through `link`. The first real app. |
| 0.3 | Looks and themes | `Style`, the ready-made scales, light and dark themes, states and screen sizes, and your own parts built on `Part`. |
| 0.4 | The computer around the app | `Files`, `Dialogs`, `Clipboard`, `Shortcut`, and settings through `Save`. A real tool, such as a notes app, can be built from here. |
| 0.5 | Sound | `Sound`, channels and fades. |
| 0.6 | Drawing | `Canvas` and the pointer events. |
| 0.7 | Bigger parts | `List`, `Tabs`, `Menu`, `Picture`, and the `Editor`, with code colouring and marks for mistakes. |
| 0.8 | Handing apps out | `veer build --app`, making one `.exe` to give to someone else. |

## After that

In no fixed order:

- **Networking,** in the App Kit: asking servers, downloads, and lasting connections.
- **Notifications and tray icons.**
- **Web apps,** with the host built for WebAssembly.
- **Websites,** as a separate library (decision 17): first a site builder that writes HTML and CSS files, using the devkit's styles; later, Cas in the browser making real HTML for interactive pages.
- **Mac and Linux** (decision 4).
- **Mobile apps,** the hardest step: touch, gestures, and app stores.
