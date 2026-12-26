# rattle-gui

A GUI engine for Windows programs whose decisions, such as what a click does or where a part stands, have promises
that a build proves. The engine draws each part itself, with GDI, and uses none of Windows' controls.

![The gallery in the dark theme: switches, buttons, checkboxes and lists of a million rows, each in every state](docs/images/gallery.png)

This is the gallery, a program that shows each ready part in each state.

The engine is written in [Rattle](https://github.com/anthropics/rattle), a Rust-like language. A **promise** says
what a function asks for (`requires`) and what is true when it returns (`ensures`). The build proves each promise
for every input. A **crate** is one library or program, in a folder of its own.

## What you can do with it

| You want to | Use |
|---|---|
| open a window that shows your own state | the trait `engine::Program` and `shell::run` |
| add a switch, a button or a checkbox | `switch::Switch`, `button::Button`, `button::Checkbox` |
| show a list of a million rows with a scroll bar | `listbox::ListBox` |
| arrange rows and columns with gaps and margins | `flow::arrange_into` |
| cut an area into tiles by weight, and find the tile under the mouse | `layout::tile_into`, `layout::find_down` |
| let a tile grow into a view, and shrink back | `Animate::Moves` in the answer of your `update` |
| test your window without touching your mouse | [gui-hands](https://github.com/vromanov/gui-hands) |

## What the engine can do now

| Area | There is | There isn't |
|---|---|---|
| Ready parts in a window | a switch between two, a button, a checkbox, a list with a selection and a scroll bar | a dialog, a progress bar |
| Parts as libraries only | a menu, a text field (password, caret, length limit), windows on top of each other with a modal one, text wrapping and selection | no program shows them yet |
| Keys | Tab, Shift+Tab, Enter, Space, Escape, Backspace, Delete, the arrows, Home, End, Page Up, Page Down, F5, typed characters | Shift or Ctrl together with an arrow or a click, shortcuts with Ctrl |
| Mouse | move, press, release, the right button, the wheel by the setting of Windows, leaving the window | double click, drag and drop |
| Animation | a zoom from a tile to an area in 200 ms, a mark that fades in in 300 ms. Your next action ends it. With "less motion" in Windows there is none | a move of parts when the layout changes |
| Layout | rows and columns with least sizes and weights, tiles by weight, a scrolling list | a grid |
| Look | dark and light as Windows is set or as you say, the accent colour, the scale of the screen, text cut with an ellipsis | your own fonts, pictures, screen readers |

A part says "draw again" exactly when it looks different, and the engine draws again only the area that your
program names.

## Get started

You need:

- Windows 11, 64-bit,
- Git,
- less than 50 MB of disk. A window test saves about 100 MB of pictures more,
- `coil` with its toolchain, from [rattle-coil](https://github.com/vromanov/rattle-coil).

There is no release yet. A release will have the gallery as a program.
**`coil` has no release yet either**, and building it takes a copy of `coil.exe`, so today only people who have one
can go on.

The engine uses [rattle-base](https://github.com/vromanov/rattle-base). Clone both into one folder:

```
git clone https://github.com/vromanov/rattle-base
git clone https://github.com/vromanov/rattle-gui
cd rattle-gui
mkdir out
coil exe crates/gallery_exe out/gallery.exe
.\out\gallery.exe dark
```

`coil exe` prints some notes and ends with `out/gallery.exe: built in` and the seconds. On the computer where this
was written it took less than 5 seconds. The last command opens the gallery. `light` in place of `dark` gives the
light theme, and with no word it takes the theme of Windows. `coil exe` writes only into a folder that exists,
so `mkdir out` comes first.

In the gallery, the first part of each row works: click it, or move the focus with Tab and press Enter. The other
parts stand still, each in one state.

## Your first window

A program has a state and three functions, which the trait `engine::Program` names:

- `update` gets an input, such as a key or a click, changes the state, and says which area looks different,
- `make_room` makes the picture large enough,
- `view` draws the state as a list of commands.

`shell::run` opens the window and calls them. Here is a whole program with one button,
[`examples/click`](examples/click/src/main.rt):

![A window with a button "Click me" and the text "Uses: 1"](docs/images/button.png)

```rust
#![dialect(Rust)]
#![targets("x86_64-windows")]

use button::Button;
use draw::{Picture, Style, BACKGROUND};
use engine::{Animate, Answer, Input, Key, Program};
use layout::Rect;
use steps::Steps;

/// What a thread tells the program: nothing, as no thread works for it.
#[derive(Drop)]
struct News;

struct App {
    button: Button,
    uses: u64,
    window: Rect,
}

impl Program<News> for App {
    /// The state after an input. `redraw` names the area that looks different now.
    fn update(&mut self, input: Input<News>) -> (Answer, Steps) {
        let changed = match input {
            Input::Sized { width, height, .. } => {
                self.window = Rect { x: 0, y: 0, width, height };
                self.button.place(Some(Rect { x: 24, y: 24, width: 160, height: 32 }));
                true
            }
            Input::Moved { x, y } => self.button.moved(x, y),
            Input::Pressed { x, y } => self.button.down(x, y),
            Input::Released { x, y } => {
                let answer = self.button.up(x, y);
                if answer.activated {
                    self.uses += 1;
                }
                answer.redraw || answer.activated
            }
            Input::Key(Key::Tab) => self.button.step(),
            Input::Key(Key::Enter) if self.button.press() => {
                self.uses += 1;
                true
            }
            _ => false,
        };
        let redraw = if changed { Some(self.window) } else { None };
        (Answer { redraw, animate: Animate::Nothing }, Steps::none())
    }

    /// Room for every command and every letter that `view` adds.
    fn make_room(&self, out: &mut Picture) -> (bool, Steps) {
        out.hold(8, 64);
        (true, Steps::none())
    }

    /// The whole picture, from the state alone.
    fn view(&self, out: &mut Picture) -> Steps {
        out.clear();
        out.fill(self.window, BACKGROUND, BACKGROUND);
        let mut steps = self.button.draw(b"Click me", out);
        let from = out.texts.len();
        steps.add(out.say(b"Uses: "));
        steps.add(out.say_number(self.uses));
        out.write(Rect { x: 200, y: 24, width: 160, height: 32 }, Style::Caption, from);
        steps
    }
}

fn main() {
    let app = App { button: Button::new(), uses: 0, window: Rect { x: 0, y: 0, width: 0, height: 0 } };
    shell::run("A button", app, |_: &App| -> Option<News> { None });
}
```

Build and start it:

```
coil exe examples/click out/click.exe
.\out\click.exe
```

This program has no proof: it is in the dialect `Rust`, which checks each index and each sum while it runs. A
program with proofs keeps its state and `update` in a library of its own, as [`gallery`](crates/gallery/src/lib.rt)
does, and has a `main` of a few lines.

For a program in a folder of your own, copy [`examples/click`](examples/click/src/main.rt) with its `WINDOWS.bazel`,
and [`examples/crates.paths`](examples/crates.paths). The second file names the folders where `//crates/NAME` is
looked for. Change its lines to lead from your folder to `rattle-gui/crates` and `rattle-base/crates`.

## The libraries

[docs/libraries.md](docs/libraries.md) lists the public functions of each one, with what they ask for and promise,
and an example that compiles.

| Crate | What it promises |
|---|---|
| `engine` | the loop of every program: each input reaches your program once, in order, and nothing is drawn again without a change |
| `shell` | nothing: it is the window, and calls Windows |
| `lent` | nothing: the calls of Windows. A program that forgets to give back what Windows lends does not compile |
| `draw` | drawing commands, colours and fonts: each text of the two themes has a contrast of at least 4.5 |
| `layout` | tiles without gap or overlap, by weight, and the right tile under a point |
| `flow` | rows and columns: exact shares, no overlap, no element leaves its parent |
| `list` | the scroll position stays valid, and the rows that show take one step each |
| `listbox` | a list with a selection and a bar: the exact state after each event and the exact picture |
| `button` | a button and a checkbox: the exact state after each event, and one use for one click or key |
| `switch` | two halves: which one is on, what turns it, and what it draws |
| `menu` | a menu at a point that stays inside the window, with one choice for one click or key |
| `field` | a text field: the picture of a password depends only on its length |
| `text` | UTF-16 text: no letter is cut in half, wrapping loses no letter |
| `window` | what a click, Tab and Enter do in one window |
| `scene` | a window as a list of elements: where Tab goes and what is at a point |
| `layers` | windows on top of each other: nothing reaches a window beneath a modal one |
| `app` | windows and text fields together: each event goes to one element or to none |
| `animation` | an animation by the clock: its place is the share of its time that has passed |
| `gallery` | the state and the picture of the gallery program |

Also there: `gallery_exe` (the gallery's `main`), and `gui_extremes` and `window_bench`, which measure speed and
are Linux programs without proofs.

## What is proved, and what isn't

One promise from [`layers`](crates/layers/src/lib.rt), the function that says which window a click goes to:

```
ensures not_beneath { (i j : ℕ) → result.0 ≡ Some i → i < j → specs.Modal layers.now j → ⊥ }
```

It says: if the click goes to window number `i`, no window `j` above it is modal. This holds for every list of
windows and every point, not only for those that a test tried.

The build proves the promises of the libraries: layout, events, focus, the ready parts, drawing commands and the
driver of the loop. It also proves a bound on the number of steps of most functions. [docs/engine.md](docs/engine.md)
lists each promise.

Not proved:

- `shell` and `lent`, which call Windows,
- your program, `examples/`, and the gallery's `main`,
- the `.exe`: it comes from the same source, but no proof covers that compiler step,
- Windows, the stack, and the time in seconds. A proof bounds steps. Seconds are measured.

## Limits

- Tried on Windows 11 on one desktop computer only.
- The window tests drive the window on a desktop that nobody sees. The wheel, typed characters and the mouse
  capture were never tried by a person. A move between two screens of different scale, an input method and a live
  change of the Windows theme were never tried.
- No screen reader can read a window of the engine.
- A window opens at 1280 x 800 pixels at every scale of the screen, so at 200% it is small.
- While you hold the title bar, news from a program's thread and timers wait.
- A field can't select or copy yet, and a list selects one row.
- A list has no double click, and Enter on a row does nothing in the gallery.
- A letter that is made of several characters, such as a flag, is never cut and counts as one step of the caret.

## Build from source and test

```
mkdir out                                      # once
coil exe crates/gallery_exe out/gallery.exe    # the gallery
coil all crates                                # the proof and the planted bugs of each library
```

The window tests need [gui-hands](https://github.com/vromanov/gui-hands) cloned beside and built, as its README
shows. From the folder of this repository, after the gallery is built:

```
..\gui-hands\out\hands.exe crates\gallery\scripts\button.txt
```

It prints a line for each picture that it saves, and ends with `All as asked.` and the number of checks. There is
one script for each part: `switch`, `button`, `checkbox` and `list`.

## Help, contributing, license

- Questions, bugs and ideas: open an issue. Maintained by [@vromanov](https://github.com/vromanov).
- [CONTRIBUTING.md](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security](SECURITY.md).
- [Apache License 2.0](LICENSE).

## The other repositories

- [rattle-coil](https://github.com/vromanov/rattle-coil): `coil`, which proves and builds Rattle code on Windows.
- [rattle-base](https://github.com/vromanov/rattle-base): proved libraries for any program.
- [gui-hands](https://github.com/vromanov/gui-hands): works a window without a person, for tests.
- [diskmap](https://github.com/vromanov/diskmap): shows what fills a disk. The first program on this engine.
- [rattle-windows](https://github.com/vromanov/rattle-windows): the Rattle prover and compiler for Windows.
- [langbench](https://github.com/vromanov/langbench): the same tasks in several languages, timed.
