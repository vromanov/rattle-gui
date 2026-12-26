# rattle-gui

A GUI engine for Windows, written in [Rattle](https://github.com/anthropics/rattle). What decides is proved: layout,
events, focus, drawing commands and the ready parts. What calls Windows is thin, and has no proof.

## Example

The gallery shows each ready part in each state:

```
coil exe rattle/gallery_exe gallery.exe
gallery.exe dark
```

A dark window with the title "Ready parts". Four rows follow: a switch in five states, a button in six, a checkbox in seven,
and a list in six, most with a million rows. The first sample of each row can be used. The last line says "Tab moves the focus.
Enter and Space use a part. A list takes the arrows, Home, End and Page keys."

## What is proved

- The layout leaves no gap and no overlap, and says which elements don't fit.
- A click reaches at most one element, and nothing under a modal window. The focus is always on a usable element.
- Nothing is drawn again without a change.
- Text is never cut inside a letter of two units. A list of a million rows takes the steps of the rows that show.
- Each text has a contrast of at least 4.5 to its ground, in the dark and the light theme.

`shell` and `lent` call Windows and promise nothing. A proof does not cover the `.exe`, Windows or the stack. Each promise:
[docs/engine.md](docs/engine.md).

## Who uses it

It uses `rattle-base`. `diskmap` is its first program. Its windows are tested without a person by `gui-hands`.

## Commands

```
coil all rattle                                  # the verdict and the planted bugs of every library
coil exe rattle/gallery_exe gallery.exe          # the gallery
```

`coil` reads `rattle/crates.paths` from its next version. Until then both commands stop at the first crate of another
repository, with `declares no library`.

How to build, prove and stay fast: see the repository `coil`.
