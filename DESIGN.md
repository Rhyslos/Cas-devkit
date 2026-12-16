# The Cas Devkit: design

A first design, written in December 2026 and brought up to Cas 0.36. (Cas was called Veer until 0.35; version numbers before that are Veer's.) **Nothing here is decided** until it's in [DECISIONS.md](DECISIONS.md); the questions still to answer are in [OPEN.md](OPEN.md).

## What the devkit is

The devkit is a library that lets a Cas program open windows, show screens, draw, and play sound. It's brought in with `import`, as Cas's decision 116 sets out. Cas itself gains no app features.

**What it's for:** desktop apps on Windows, such as tools, editors, players, launchers and small utilities. Mac and Linux are left for later (decision 4), so the devkit is kept easy to move: Rust pieces that run on all three, file paths written with `/`, shortcuts named by meaning (`Ctrl+S` becomes `Cmd+S` on a Mac), and Windows-only extras such as tray icons kept apart.

**The ground rules it follows**, taken from Cas's own:

- **Built from Cas's own ideas.** Screens are assemblies, buttons are modules, looks are styles, and clicks are events you `link`. Someone who knows Cas for games already knows most of the devkit.
- **No new keywords.** Everything the devkit adds is a module, a state, a data block or an event. It's a host's library, as Cas's rulebook section 18 sets out for any host.
- **Mistakes in plain words.** The devkit's own messages follow Cas's decision 117: what went wrong, the line, and how to write it right.
- **Versatile by building on it.** Every ready-made part is built on one module, `Part`. Your own parts build on it with `like`, and a `Canvas` draws anything the ready-made parts can't.

**What it is not:** a game engine, or a way to make websites (decision 19): websites are better made with JavaScript and the web's own tools. Web apps and phone apps come later from the devkit itself (see the roadmap).

## How it fits together

```mermaid
flowchart TB
    app["Your app (main.cas)<br/>screens, sounds and logic, written in Cas"]
    kit["Cas Devkit (libraries/cas-devkit)<br/>parts, styles, sound and more, in plain Cas<br/>imported as &quot;cas-devkit&quot;"]
    native["The host's own small library, &quot;app&quot;<br/>windows, drawing, sound and dialogs, filled in by the host"]
    host["Host (Rust)<br/>runs the Luau that Cas becomes<br/>windows, text and drawing: egui on wgpu<br/>layout: Taffy (CSS Flexbox and Grid)<br/>sound: kira; dialogs: rfd"]
    os["Windows: screen, speakers, files"]
    engine["Cascade Engine<br/>games use the same host pieces"]
    app -- import --> kit
    kit -- import --> native
    native -- "methods filled in by the host" --> host
    host -- system calls --> os
    engine -.-> host
```

An app only ever talks to the devkit. The devkit is ordinary Cas, and only it talks to the host's small library underneath (decision 15). So the host can be swapped later without any app changing.

## A first app

A tiny music player shows the whole devkit at once: a window, a screen of parts, a file dialog and sound. It's written to Cas 0.36: fields straight in the module (0.28), `init { }` for setting up parts, and a state's option without its name where Cas knows the state (`state: Paused;`, 0.27).

```
-- main.cas
import Window, Column, Row, Label, Button, Slider, Sound, Dialogs from "cas-devkit";

state Mode = [Empty, Playing, Paused];

assembly Controls like Row {
    Button open;
    Button play;
    Slider volume;

    init {
        open.text: "Open…";
        play.text: "Play";
        play.enabled: false;
        volume.value: 0.8;
    }
}

assembly Player like Column {
    Label title;
    Controls controls;
    Sound song: nothing;
    state: Mode.Empty;        -- the full name here: it tells Cas which state the player has

    init {
        title.text: "Pick a song";
    }

    link controls.open.Pressed: chooseSong;
    link controls.play.Pressed: togglePlay;
    link controls.volume.Changed: setVolume;

    async method chooseSong() {
        string path: await Dialogs.openFile(["mp3", "ogg", "wav"]);
        is path == nothing? then {
            return;              -- the person pressed Cancel
        }
        song: new Sound { file: path, volume: controls.volume.value };
        title.text: path;
        controls.play.enabled: true;
        state: Paused;
    }

    method togglePlay() {
        check state {
            when Empty { }
            when Playing {
                song.pause();
                controls.play.text: "Play";
                state: Paused;
            }
            when Paused {
                song.play();
                controls.play.text: "Pause";
                state: Playing;
            }
        }
    }

    method setVolume(float level) {
        is song != nothing? then {
            song.volume: level;
        }
    }
}

Window main: new Window { title: "Tiny Player", size: [360, 160] };
main.show(new Player);
end
```

**How it reads:** each screen is an assembly, and its parts are made along with it. Clicks reach methods through `link`, as doors reach alarms in Cas's rulebook. The player's own state decides what the Play button does, and `check` makes sure every state is handled.

**When it ends:** the file runs top to bottom, then the app keeps going while any window is open. Closing the last window ends it.

## Windows and the app's life

A `Window` is a template module: each `new Window` opens one more window. `App` is a `single module` for things that belong to the whole app.

```
Window main: new Window { title: "Notes", size: [800, 600], resizable: true };
main.show(new NotesScreen);

link main.Closing: askToSave;        -- before it closes; askToSave can call main.stayOpen()
link App.Waking: refreshList;        -- the app came back to the front
```

| Window has | What it does |
| --- | --- |
| `title`, `size`, `at`, `minSize`, `resizable`, `icon` | fields, read and changed like any other |
| `show(part)` | puts a screen in the window, replacing the one before |
| `close()`, `focus()`, `stayOpen()` | close it, bring it to the front, refuse a close in progress |
| a state: `WindowState = [Normal, Minimised, Maximised, Fullscreen]` | read from anywhere; changed through `maximise()`, `fullscreen()` and the like, as Cas asks |
| events `Closing()`, `Closed()`, `Resized(Vector2 size)`, `FilesDropped(Array(string) paths)` | linked like any event |

**The app's life** is a state on `App`: `[Starting, Running, Closing]`. `enter` and `exit` on it give an app one place for start-up and clean-up. Cas's own `quit;` ends the app, asking first (decision 11): each window gets `Closing`, so unsaved work can be saved or the quit refused with `stayOpen()`. Then the devkit runs `exit Running` and closes every window.

**Frames.** Cas already has a frame loop, and a program ends when nothing is left to happen. For an app, an open window counts as something happening, so the app runs until its last window closes or `quit;` runs. Games redraw every frame; apps shouldn't, or a laptop's battery drains while a window sits still. So the devkit redraws only when something changes: a field, a tween, a timer. **`update` blocks pause too** (decision 10): they run only while a tween, timer or `redraw()` is waiting, or every frame with `App.alwaysUpdate: true`.

**Problems while running** follow Cas's decision 129: without `strict;`, a problem stops only the method or event that hit it, and the app carries on. That suits apps well: a broken button shouldn't close a document with unsaved work.

**Several windows** are just several `new Window`s. A dialog of your own is a small window with `modal: true`, which blocks its parent until closed.

## UI: screens built from parts

Every piece of a screen is a **part**: a module built on `Part`. A part keeps itself on screen; you change its fields and the devkit redraws. Nothing has to be redrawn by hand.

**The ready-made parts:**

| Part | For | Its events |
| --- | --- | --- |
| `Label` | text to read | |
| `Button` | a click | `Pressed()` |
| `TextBox` | typing a line, or many with `lines: true` | `Changed(string text)`, `Submitted(string text)` |
| `CheckBox`, `Switch` | yes or no | `Changed(bool on)` |
| `Slider` | a number between two ends | `Changed(float value)` |
| `Choice(T)` | one option from a list, or from a state's options: `Choice(Mood) mood: new Choice;` | `Changed(T picked)` |
| `Picture` | an image file | |
| `List(T)` | many rows of any type, only the visible ones drawn: `List(Note) notes: new List;` | `Picked(T row)` |
| `Tabs` | pages, one shown at a time | `Changed(key page)` |
| `Canvas` | free drawing (see *Drawing*) | `Drawn()`, plus the pointer events |
| `Editor` | code and long text (see *Text editing*) | `Changed()`, `CursorMoved(int line, int column)` |
| `Menu`, `MenuBar` | menus, and right-click menus | `Picked(key item)` |

Every part also has `visible`, `enabled`, `tip` (the hover text) and `size`, and the events `Hovered()` and `Focused()`.

**Layout** comes from three containers: `Column` stacks its parts top to bottom, `Row` side by side, and `Stack` on top of one another. Parts appear in the order they're written in the `has`. A part's `grow: 1` lets it take the space left over. That covers most app screens without placing anything by numbers.

**Screens that change while running**, like a list of files, add parts with `add` and take them away with `destroy`, as anywhere in Cas:

```
link newNote.Pressed: addNote;

method addNote() {
    notes.add(new NoteCard { title: "Untitled" });
}
```

**Looks** come from styles, described in the next section.

**Your own parts** build on `Part` or on a ready-made one: `module ColourPicker like Part { … }`. That's how the devkit stays versatile without growing: whatever it lacks, an app or another library can add.

**Cas's newer module tools fit parts well** (0.17 to 0.25):

- **`private`** keeps a part's insides to itself, so an app can't break a `List` by changing its scroll position from outside.
- **`base.paint()`** lets your own part draw what the part it's built on draws, then add to it.
- **Abilities** describe what different parts can do alike: `ability Focusable { method focus(); }`, then `module ColourPicker like Part can Focusable`. Keyboard navigation can then move through anything that `can Focusable`, ready-made or your own.
- **`static`** suits counts and shared settings, such as `Window.count` for how many windows are open.
- **Modules that take a type** (0.25) let a part hold whatever an app gives it, checked before running: a `List(Note)` gives back `Note`s, never something else.

## Styling: as versatile as CSS

**Decided 9 December, changed 16 December** (decisions 6, 8 and 18). The goal, set by the project lead: styling as versatile as CSS and Tailwind, so any look a web page can have, an app can have too.

**Two ways to style, working together** (decision 18), as on the web:

- **Style sheets, like CSS files:** rules that pick parts out, such as every `Button`, or every part tagged `Danger`. They give a whole app its look without naming styles part by part.
- **Tailwind-like styles inside a module:** short ready-made styles combined on the part itself, `style: [Pad.s4, Round.lg, Bg.white];`, for people who build their UI pieces as modules and style them where they're written.

**A part's own styles win over the sheet's,** as Tailwind and inline styles win over CSS files on the web: the sheet gives the default look, and a module overrides it where it says so. Both are built from the same `Style` module, below.

**A style is a module, `Style`,** not a data block. A data block needs every value written out every time, which would be unbearable for a look with thirty settings. A module keeps a default for everything you don't name, as CSS does:

```
Style card: new Style { padding: Space.s4, corners: 8, background: Colours.white };
Style primary: new Style { background: Colours.blue500, text: Colours.white };

saveButton.style: [card, primary];      -- later ones win, as in CSS
```

- **Only what you name changes;** everything else keeps its default.
- **A style is shared, like a CSS class.** Change `card` once and every part using it updates, since modules are shared and data is copied (Cas's rulebook section 13).
- **A list of styles combines them** in order, as Tailwind's `class="p-4 rounded bg-blue-500"` does. Later styles win where they name the same thing.

**What a style can set,** the same ground CSS covers:

| Group | Settings |
| --- | --- |
| Size | `width`, `height`, `minWidth`, `maxWidth` and the like: a number, `Size.grow`, or `Size.fit` (as small as its insides) |
| Layout of its insides | `direction` (row or column), `gap`, `align`, `justify`, `wrap`, and `columns` and `rows` for grids |
| Space | `padding`, `margin` |
| Colour | `background` (a colour or a gradient), `text`, `opacity` |
| Edges | `border`, `borderColour`, `corners`, `shadow` |
| Text | `font`, `textSize`, `weight`, `lineHeight`, `textAlign` |
| Movement | `transition` and `ease`: seconds to slide between looks, and how (`Ease.Out`), using Cas's own tweens |

**Ready-made scales,** like Tailwind's, so an app's spacing and colours stay consistent: `Space.s1` to `Space.s16`, `Colours.blue50` to `Colours.blue900` (and every other colour), `Text.small` to `Text.huge`, `Corners.small` to `Corners.round`. **A theme** changes what those scales hold, so swapping a theme with `App.theme: Themes.Dark;` changes every part that uses them. The devkit comes with a light and a dark theme that follow Windows' own setting.

**Colours** are Cas's own `Colour`, which since 0.26 can be mixed and changed: `Colours.blue500.withAlpha(0.5)`, `a.lerp(b, 0.3)`, and `Colour.fromHSV(210, 0.8, 0.9)`, so a theme can work out its shades instead of listing each one.

**States,** like CSS's `:hover`: a part's `hover`, `pressed`, `focus` and `disabled` each take a style, which changes only what it names.

```
saveButton.hover: new Style { background: Colours.blue600 };
saveButton.disabled: new Style { opacity: 0.5 };
```

**Screen sizes,** like CSS breakpoints: a part's `narrow` and `wide` styles are used when its window is narrower or wider than the app's breakpoint, so one screen can rearrange itself as its window is resized.

**Style sheets** are a `Sheet`, usually in a file of their own:

```
-- styles.cas
export state Tag = [Danger, Primary, Quiet];

export Sheet app: new Sheet;

app.every(Button, new Style { padding: Space.s4, corners: 8 });
app.hover(Button, new Style { background: Colours.blue600 });
app.tagged(Tag.Danger, new Style { background: Colours.red500, text: Colours.white });
```

```
deleteButton.tags: [Tag.Danger];
```

- **`every(Button, …)`** styles every button, your own parts built on `Button` included, since `like` makes them buttons too.
- **`hover(Button, …)`**, and `pressed`, `focus` and `disabled` beside it, style every button in that state, as CSS's `:hover` does.
- **`tagged(Tag.Danger, …)`** styles every part carrying that tag. Tags are the app's own state, so a misspelt tag is caught before running.
- **Order, as in CSS:** the devkit's own look first, then `every` rules, then `tagged` rules, then the part's own `style`, then its state styles (`hover` and the rest). Where two rules at the same step set the same thing, the later one wins.
- **Seeing where a value came from:** with two systems, "why is this button blue?" needs an answer. Ledger will show each of a part's values and the rule or style it came from, as a browser's developer tools do.

**Tailwind-like styles** are tiny ready-made `Style`s with short checked names, combined in a list, exactly as Tailwind combines its classes:

```
module Card like Part {
    style: [Pad.s4, Round.lg, Bg.white, Shadow.md];
    hover: [Shadow.lg];
}
```

| Tailwind | Cas Devkit |
| --- | --- |
| `p-4`, `px-2`, `m-4` | `Pad.s4`, `PadX.s2`, `Margin.s4` |
| `rounded-lg` | `Round.lg` |
| `bg-white`, `text-blue-500` | `Bg.white`, `Fg.blue500` |
| `shadow-md` | `Shadow.md` |
| `flex-col`, `gap-2` | `Column`, `Gap.s2` |
| `w-full` | `Width.full` |

**Checked before running.** Tailwind's short codes (`"p-4 bg-blue-500"`) are text, so Cas couldn't check them before the app runs: a misspelt code would only fail while running. Names such as `Space.s4` are a little longer, but they're checked before running, and Ledger can suggest them as you type.

## Drawing: the Canvas

A `Canvas` is a part you draw on yourself, for charts, editors, colour wheels, or anything the ready-made parts can't do. It uses Cas's own `Vector2` and `Colour` types, so nothing new has to be learnt.

```
module Clock like Canvas {
    link Drawn: paint;

    method paint() {
        Vector2 mid: size / 2;
        Vector2 up: [0, -60];
        Vector2 top: [0, -70];
        circle(at: mid, radius: 80, fill: "#f4f4f4", line: "#333333");
        line(from: mid, to: mid + up, width: 3, colour: "#333333");
        text(words: "12", at: mid + top, size: 14);
    }
}
```

Cas says a call names all its values or none, so drawing calls with options name every value. That rule stays (decision 20): it's longer, but a call always reads the same way.

| Canvas tool | Draws |
| --- | --- |
| `rect(at, size)`, `circle(at, radius)`, `line(from, to)` | shapes, with `fill`, `line`, `width` and `corners` as named values |
| `path([…])` | a shape through a list of points |
| `text(words, at)` | text, with `size`, `font` and `colour` |
| `picture(file, at, size)` | an image |
| `clip(at, size)`, `unclip()` | limits drawing to a box |
| `redraw()` | asks for `Drawn` again: after a change, or every frame for animation |

**The pointer:** a canvas sends `PointerDown(Vector2 at)`, `PointerMoved(Vector2 at)`, `PointerUp(Vector2 at)` and `Scrolled(float amount)`. That's enough for drag-and-drop, drawing apps and custom controls.

**Speed:** the canvas keeps what was drawn until `redraw()` is called. A still picture costs nothing, and only canvases that change are drawn again.

## Text editing: the Editor part

An `Editor` is a ready-made part for serious text: code, long documents, logs. `TextBox` stays for short typing. An editor is hard to build well on a `Canvas`, so it belongs in the devkit.

```
Editor code: new Editor { lineNumbers: true, wrap: false, language: "cas" };
code.text: await Files.read(path);

Shortcut findKey: new Shortcut { keys: "Ctrl+F" };
link code.Changed: markUnsaved;
link findKey.Pressed: code.find;
```

A `link` goes to a module's event, so a shortcut is a small module of its own (`Shortcut`), not a call.

| Editor has | What it does |
| --- | --- |
| `text`, `lines()`, `cursor`, `selection` | the whole text, a count of lines, where the cursor is, what's selected |
| `undo()`, `redo()` | undo and redo across every change, kept per editor |
| `find()`, `replace()` | the find-and-replace bar, ready-made |
| `goTo(line)`, `insert(text)` | jump to a line; type text at the cursor |
| `lineNumbers`, `wrap`, `readOnly`, `font`, `tabSize` | fields for how it looks and behaves |
| `language` | colours code by its kind: Cas first, more added as libraries |
| `marks` | an `Array` of underlines and notes on lines, for errors and warnings |
| events `Changed()`, `CursorMoved(int line, int column)`, `Saved()` | linked like any event |

**Big files stay fast:** the editor only draws the lines on screen, so a file of a million lines opens as quickly as a short one.

**Colouring code and marks come in the first version** (decision 13), with the rest of the Editor. Colouring comes from a language description, a data block listing its words, comments and text. A new language is a library that supplies one. With `marks`, an editor could show `cas check --json` mistakes as you type, which is the start of an editor for Cas written in Cas.

## Audio

A `Sound` is a template module: one for each sound you want to control. Short sounds load fully; long ones (music, podcasts) stream from the file, so a three-hour file starts at once.

```
Sound click: new Sound { file: "sounds/click.wav", channel: Channel.Effects };
Sound song: new Sound { file: "music/theme.ogg", channel: Channel.Music, repeat: true };

click.play();
song.play();
tween song.volume: 0 over 2;          -- fade out over two seconds
link song.Finished: playNext;
```

| Sound has | What it does |
| --- | --- |
| `play()`, `pause()`, `stop()` | start, pause where it is, or stop and go back to the start |
| `volume`, `speed`, `pan`, `repeat` | fields: loudness 0 to 1, playback speed, left to right from -1 to 1, play again at the end |
| `at`, `length()` | where it is now in seconds (set it to jump), and how long it is |
| a state: `[Stopped, Playing, Paused]` | read from anywhere |
| events `Finished()`, `Failed(string message)` | linked like any event |

**Channels** group sounds so one slider controls many: `state Channel = [Music, Effects, Voice]`. `Audio.volume[Channel.Music]: 0.5;` sets one group, and `Audio.volume[Channel.Music]` reads it, keyed by a state's option as in Cas's rulebook section 10. `Audio.muted: true;` silences everything.

**Formats:** WAV, OGG and MP3 to start with, and FLAC if the library underneath gives it for free.

**Later, if apps need it:** recording from a microphone, choosing the speaker, and effects such as echo. These are left out of the first version to keep it small.

## Networking

**Networking comes from the engine** (decision 21). The engine builds networking as a library, and the devkit gets a copy of it when it's done, so games and apps network the same way. What follows is the devkit's earlier sketch, kept as a wish list to compare against the engine's library; the engine's version replaces it. Cas has `Json` since 0.36: `Json.read` reads text straight into a data block, giving `nothing` with a warning when it doesn't fit, as `Save.read` does. That's what the plan below needs for data blocks crossing the network.

**Asking a server, and getting an answer** (the web's usual way, called HTTP):

```
import Web from "cas-devkit";

data Weather {
    float temperature;
    string sky;
}

Weather today: await Web.getData("https://example.com/weather");   -- nothing if it doesn't fit
string page: await Web.get("https://example.com");
await Web.post("https://example.com/scores", score);
```

- **Data blocks cross the network** as they cross into saves: an answer that doesn't fit the data block gives `nothing`, never half a value (as Cas's rulebook section 15 does for saves).
- **Downloads** report progress through an event, for a progress bar: `Download d: Web.download(url, path); link d.Progress: bar.setValue;`.
- **Problems** (no internet, a server error, a time limit) stop with a plain message, which `try` can catch.
- **Safe by default:** only `https://` addresses work unless a program asks for plain ones by name.

**Staying connected** to a server, for chat, live updates or turn-based multiplayer, uses a `Connection`:

```
Connection chat: new Connection { address: "wss://example.com/chat" };
link chat.Received: showMessage;
chat.write("Hello!");
```

A connection has a state, `[Connecting, Open, Closed]`, and the events `Received(string text)` and `Lost(string reason)`. Its method is `write`, not `send`, because `send` is already a Cas word for events.

**Not here:** fast-action multiplayer for games, where every millisecond counts, needs a different kind of connection (UDP). That belongs to the engine, not the devkit.

**Underneath:** the engine already includes ureq for HTTP. A library such as tungstenite would add the lasting connections.

## Everything else apps need

Beyond drawing and sound, most Windows apps need the pieces below. Each is a ready-made module in the devkit. Anything that waits on the person or the computer is `async`, so the app never freezes while it waits.

| Need | Module | Example | When |
| --- | --- | --- | --- |
| Reading and writing files | `Files` | `string text: await Files.read(path);` | first version |
| Open, save and folder dialogs | `Dialogs` | `string path: await Dialogs.saveFile("notes.txt");` | first version |
| Message boxes | `Dialogs` | `bool sure: await Dialogs.ask("Delete this note?");` | first version |
| Keyboard shortcuts | `Shortcut` | `Shortcut saveKey: new Shortcut { keys: "Ctrl+S" }; link saveKey.Pressed: save;` | first version |
| Settings kept between runs | `Save` | already in Cas (rulebook section 15) | first version |
| Copy and paste | `Clipboard` | `Clipboard.text: note.text;` | first version |
| Opening a link or a file in its own app | `System` | `System.open("https://example.com");` | first version |
| Text in other languages, and right-to-left | built into `Label` and `TextBox` | nothing to write | first version |
| Screen readers and keyboard-only use | built into every part | nothing to write | first version |
| Sharp text on high-resolution screens | built in | nothing to write | first version |
| Making an installable `.exe` | the `cas` command | `cas build --app main.cas` | first version |
| Notifications | `Notify` | `Notify.show("Download finished");` | later |
| Fetching from the internet (see *Networking*) | `Web` | `string page: await Web.get(url);` | later |
| A tray icon | `Tray` | `Tray.icon: "icon.png";` | later |
| Watching a folder for changes | `Watcher` | `Watcher w: new Watcher { folder: path }; link w.Changed: reload;` | later |
| Dates and clocks | `Time` | `print(Time.now().day);` | later |

**Three of these matter more than they look.** Screen readers, other languages and sharp text can't be added later without redoing every part. So they're in the first version even though no one asks for them at the start.

## The layer underneath

**Decided 9 December (decision 7): option E below, the engine's own pieces for windows and drawing, with Taffy for CSS's own layout, and every part drawn by the devkit itself,** so styling can be as versatile as CSS. Luau can't open a window, draw or play a sound by itself. So the devkit needs a small Rust program around Luau, a *host*, that does those things when the devkit asks.

**How the devkit reaches the host: in two layers** (decision 15).

- **The devkit itself is a library,** as Cas 0.25 sets out: a folder, `libraries/cas-devkit/`, with its own `main.cas`, kept in each app's project and imported by name, `import Button, Window from "cas-devkit";`. It's plain Cas that anyone can read: every part, style, sound and dialog the app uses.
- **The host gives only a small library underneath,** `"app"`, as Cas's rulebook section 18 allows for any host (the engine's is `"game"`). Its methods are filled in by the host's own Rust: open a window, draw a shape, play a sound, show a file dialog. Only the devkit imports it; apps never do.

```
-- the host's library, "app": small and plain, used only by the devkit
export single module Native {
    method int openWindow(string title, Vector2 size) {
        return 0;          -- stands in outside the host; the host fills in the real one
    }

    async method string openFile(Array(string) kinds) {
        return nothing;
    }
}
```

```
-- libraries/cas-devkit/main.cas: the devkit, in plain Cas
import Native from "app";

export module Window {
    string title: "";
    Vector2 size: [800, 600];
    private int id: 0;

    init {
        id: Native.openWindow(title, size);
    }
}
```

The host library's own versions stand in when there's no host, so `cas check` and `cas test` still work on an app. One-of-a-kind modules such as `App`, `Dialogs`, `Files`, `Clipboard` and `Audio` are written `single module`, as Cas 0.17 asks.

**Most of the host already exists.** Cas can be run from Rust a frame at a time, with the host's library and fields (`translate_hosted`, `V.hosted`), as the engine does. The devkit's host is that, plus a window loop and the Rust versions of `"app"`'s methods.

**The choices for the host:**

| Option | Good | Bad |
| --- | --- | --- |
| A. The engine's stack: eframe and egui on wgpu, rfd for dialogs | Already in the engine, so one layer for both. Many ready-made controls, screen-reader support through AccessKit, and redraws only when something changes. | egui has a look of its own, and deep restyling is limited. It redraws a whole window at a time rather than single parts. |
| B. Our own drawing on wgpu, with separate libraries for windows, text and screen readers | Full control of every pixel and the look. | Months of work before the first button, and screen readers and other languages are hard to get right. |
| C. A web view inside a window (as Tauri does) | Web pages can do anything on screen. | Two worlds to bridge, a heavy program, and a step towards web development inside the devkit. |
| D. Windows' own controls | Looks exactly like Windows. | Windows only, and an old, awkward base to build on. |
| **E. The engine's pieces, Taffy for layout, and parts drawn by the devkit** (chosen) | Taffy is a Rust library that lays things out exactly as CSS's Flexbox and Grid do. egui still gives windows, text and screen-reader support, and its drawing tools draw corners, borders and shadows. Every look CSS can make, the devkit can make. | More work than plain egui: every part's drawing and behaviour is the devkit's own. |

Option A would get apps running soonest, but egui has a fixed look of its own, and restyling it can't reach CSS's freedom. Option E keeps A's shared pieces and adds that freedom, without putting a web browser inside every app as C would. The devkit's Cas side (parts, styles, events) doesn't depend on egui, so the drawing could still move to option B later without any app having to change.

**Sound uses kira** (decision 14), a Rust sound library built for games, with mixing groups and smooth fades that suit the channels above. Sound isn't in the engine yet; using kira there too would let both share one library.

Sources: the engine's Cargo.toml and README, read 2 December 2026 ([Cascade Engine](https://github.com/Rhyslos/Cas-Game-Engine)); Cas's rulebook, DECISIONS.md and CHANGELOG.md at 0.18 ([Cas](https://github.com/Rhyslos/Cas)).

## What's still needed

**Nothing more in the language.** Cas 0.36 has the whole rulebook, the project lead's 2 December answers (`init`, `quit;`, `strict;`) and a way to run inside a host (section 18). The devkit needs only its own pieces:

1. **The devkit's library,** `libraries/cas-devkit/`: the modules in this document, written in Cas.
2. **The host's small library,** `"app"`: the few methods the host fills in, with stand-ins.
3. **The host program in Rust:** a window loop around Cas's frame-by-frame runner, filling in the library's methods for windows, drawing, sound and dialogs.
4. **A way to give an app to people:** `cas build --app`, packing the host, the library and the app into one `.exe`.

These are built here, in this repo, using Cas as a Rust library, as the engine does.
