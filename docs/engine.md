# The GUI engine: parts and promises

The engine is written in Rattle, and the disk map, in the repository `diskmap`, is its first program. A proof can cover the parts that only compute. It can't cover Windows or the graphics driver, so those stay behind a thin edge.

```
Windows events -> focus and clicks -> tree of elements -> layout -> list of drawing commands -> renderer
                  \_____________________ proved ______________________________________/   \_ measured _/
```

The proved part is made of pure functions. `update(state, input)` changes the state, and `view(state)` gives the drawing commands. They read no clock and no file, and change nothing that they weren't given. The state is passed on and not copied, so this costs no time and no memory. The library `patterns` of
[rattle-base](https://github.com/vromanov/rattle-base) has a small example.

Every program runs in one loop. It gives the trait `Program` of `crates/engine`: `update`, `make_room` and `view`. A program handles the
inputs that it knows and leaves all else to one last arm, so a new input of the engine touches no program. What each input means stands at
`Input` and `Key` in `crates/engine/src/lib.rt`. The pure `Driver` of the same
library carries the animation and the theme. `crates/shell` is the window: it turns messages into inputs, draws commands, and sets timers as the
driver says. `crates/draw` holds the commands. The disk map's program is `map`, in the repository `diskmap`. The engine imports
nothing of the disk map.

## Ready parts and the gallery

A ready part is a library with promises, such as `crates/switch`. The program puts it to a place that `flow` gives, passes it the events that
are its own, and lets it draw with its labels. A part says "draw again" exactly when it looks different. `draw` reads nothing but its place
and its look, so a part that says no has the same picture, although it can have changed inside: a button that is held and dragged off
looks at rest. The program decides which part hears a key, and it moves the focus from part to part.

A button and a checkbox (`crates/button`) act when the left button of the mouse comes up over them after it went down over them, and on
Enter or Space when they have the focus. One that can't be used or isn't shown takes nothing. Proved: the exact state after each event,
when a part counts as used, "draw again" exactly when the look changes, and the exact commands of `draw`. The switch acts when the
mouse's button goes down.

A button stays lit under the mouse after a click, and goes out when the mouse leaves the window. After each click `shell` gives the mouse
back, and Windows says that as "came up outside". So a button that holds nothing ignores a release.

A list (`crates/listbox`) has a selected row, and the wheel, the keys and a bar that can be dragged move it. It holds no row: it knows how
many there are and which are seen, and the program writes each seen label at the place that the list gives. So a million rows cost what a
hundred cost. How far a step of the wheel goes is Windows' setting, which the wheel's input brings along. A click on the bar beside the
thumb moves a page, and the thumb is at least a row high.

`crates/gallery` is the second program on the engine, `out/gallery.exe` (`coil exe crates/gallery_exe out/gallery.exe` into a folder that exists, with `dark` or
`light` for the colours).
It shows each ready part in each state: the first sample can be used, the others stand still.

## A window that a person resizes

Windows resizes a window in a loop of its own, inside of the window procedure. The procedure of the compiler's runtime only
queues what it is told, so inside of that loop the program draws nothing and hears no timer until the button comes up.

So `lent` takes the press on the border, and the "Size" of the window's menu when it comes as a message of its own, before
Windows does. It moves the edges itself, and has the window painted after each step. Measured on a hidden desktop of a Windows 11
desktop computer that was busy with other builds: a step is drawn in 14 to 17 ms in the mean, 25 ms at the worst,
from 1200 x 700 to 2220 x 1160, for the gallery and for the disk map of a small folder.

- The title bar still moves the window in Windows' loop, which keeps the snapping to the sides. Meanwhile the news wait.
- Lost with the loop: a top or bottom border dragged to the screen's edge no longer snaps to the whole height. A double click
  on it still does.
- Not tried: "Size" chosen in the window's menu by a person. If Windows sends that command and doesn't queue it, its own loop runs.
- `theme` is a message of our own, `WM_CHOOSE_COLOURS`, that every window of the engine understands.

## Promises

| Part | Promise | State |
|---|---|---|
| Gallery | the mouse, the wheel and the keys reach the switch, the button, the checkbox and the list that can be used, and no sample changes. Tab goes round the two halves, the button, the checkbox and the list. The count of uses grows with each use of the button. A new size places all parts anew, each inside the window. "Draw again" is said exactly when a part's state or the count changed | proved in `crates/gallery` |
| Gallery | a picture is the background, each title and caption, each part, the count of uses and the line about the keys, each at its place and in this order. A frame takes no new memory | proved for `view` in `crates/gallery`, for the area of each command. Which words stand in an area isn't promised |
| Switch between two | if it says that it needn't be drawn again, it is as before. A drawing adds at most six commands and no more text than its two labels | proved in `crates/switch` |
| Button and checkbox | the exact state after each event. Used only by a release over one that was held, or by Enter or Space with the focus. "Draw again" exactly when the look changes. A button at most 3 commands, a checkbox 4, and no more text than the label | proved in `crates/button` |
| List | the exact state after each event. "Draw again" exactly when the look changes. Never more rows seen than fit or than the program has room for. The rows stay inside the list, the thumb inside its bar. A frame takes no new memory | proved in `crates/listbox`. That its time doesn't grow with the rows is measured by `gui_extremes` |
| Layout | rectangles stay in the window, none overlap, and they leave no gap | proved |
| Layout | they keep the items' order, and each cut gives space by weight | proved |
| Layout | the item under the mouse is the right one | proved |
| General layout | direct children keep their order, stay inside the container, and do not overlap | proved for `place_children` and `arrange_into` in `crates/flow`, with `TreeApart` and `TreeInside` for every parent |
| General layout | each child gets its minimum or its weighted share | proved for `place_children` and `arrange_into` in `crates/flow` |
| General layout | a placement that is too small carries its needed and available sizes | proved for `with_overflow`, `mark_overflows` and `arrange_into` in `crates/flow` |
| General layout | a flat tree is laid out in fixed passes without recursion | proved for `arrange_into` in `crates/flow` |
| Text | UTF-16 encoding keeps every scalar and uses a pair above `0xFFFF` | proved for `encode` in `crates/text` |
| Text | the edge measures where each UTF-16 unit of a text ends. A list of the wrong length, or one that falls, is refused. A surrogate pair is one letter | proved for `Ends::of` in `crates/text`, for any rising numbers. `lent::Ruler` asks Windows for them, with no proof |
| Text | a text that fits stays whole. Else it is the longest beginning that fits with an ellipsis, or nothing if the ellipsis alone does not fit | proved for `fit` and `whole` in `crates/text` |
| Text | line breaks lose no letter and repeat none. Each line fits its place, unless it is one letter that is wider. A line ends behind its last space, if it has one | proved for `wrap` in `crates/text`, with `WrapProperties` |
| Text | a click puts the caret at the nearest border between two letters. From a border back to its caret is the same caret, if no letter has the width 0 | proved for `Ends::caret_at` and `Ends::place` in `crates/text` |
| Text | mouse and key selection stay inside the text, and the clipboard returns the selected range | proved for `select_at`, `select_key` and `clipboard` in `crates/text` |
| Text | IME insertion keeps every UTF-16 surrogate pair together | proved for `ime_insert` in `crates/text` |
| Long lists | scrolling clamps the position, also after the list gets shorter | proved for `max_offset`, `scroll_to` and `shorten` in `crates/list` |
| Long lists | the visible rows take exactly one step for each row that shows | proved in `crates/list`, measured with `crates/gui_extremes`: a fixed 10-row window stays at about 0.09 µs while the list grows to a million rows, and a growing window takes about 0.56 ms |
| Long lists | wheel, keys, the bar and focus keep the position valid and show the focused row | proved for `wheel`, `key`, `bar` and `focus_into_view` in `crates/list` |
| Focus | it is only on an element that exists, is enabled, and is visible with all that is around it | proved in `crates/scene` |
| Focus | Tab goes to the nearest active element after this one, or to the first one after the last | proved in `crates/scene` |
| Window | a click presses the active element on top at the point, Tab moves on, Enter presses what has the focus | proved in `crates/window` |
| Window | an event says "draw again" exactly when something changed | proved in `crates/window` |
| Window as a part of a larger one | Tab and Shift+Tab go on by one active element, and past the last or before the first none keeps the focus. The focus can be given to one element, or taken away | proved in `crates/window` |
| Window | a drawing fits the buffer, keeps the order of the elements, and leaves the rest of the buffer | proved in `crates/window`. |
| Animation | its place is the share of its time that has passed, so a slow frame makes it coarser and never longer. A user event finishes it, and reduced motion finishes it at once | proved for `update` and `value` in `crates/animation`, and for every program in `crates/engine` |
| Switch between two | a click on a half and Enter on the half with the focus turn it, a click elsewhere changes nothing, Tab and Shift+Tab go from half to half and then leave it, and it draws exactly its two halves with their labels | proved in `crates/switch` |
| Picture | it has each element that one can see once, in order, and no other | proved in `crates/scene` |
| Window as a list | `add` takes every node that an element can hold | proved in `crates/scene`. |
| Modal window | no click and no key reaches what is under it, and a click gets lost only because of it | proved in `crates/layers` |
| Joined app | a click in a field puts the caret at the border nearest to it, by the letter ends that the edge measured. Ends that are not one for each character leave the caret. Keys go to the field with the focus | proved in `crates/app` |
| Joined app | a modal window gets the key instead of the window beneath it, and closing it restores the focus | proved in `crates/app` |
| Joined app | an event goes to exactly one element, or to none | proved in `crates/app` |
| Joined app | a click on an active element names it, and a character or Backspace names the field with the focus. That field is still there afterwards. Without a target nothing changes | proved in `crates/app` |
| Mark of a tile | a fill goes from the colour that it has without the mark to its own: at strength 0 each of its three parts is that of the first, at 1000 that of the second, and between them it lies between the two | proved for `fill_colour` in `crates/draw` |
| Zoom | the rectangle on the way from a tile to the area never leaves the area and always holds the tile. It is the tile at the start and the area at the end | proved for `grown` in `crates/engine` |
| Theme | dark and light palettes, contrast colours, and the system accent | proved in `crates/draw` |
| Contrast | each text has at least 4.5 to each ground that it can stand on, in both themes: large, small and hint letters on the background, and those on what is on and on what is off. No accent colour of Windows is behind a text or in one: it only rings what has the focus | proved by `readable` in `crates/draw/proofs`, with the curve of sRGB checked for each part of those colours |
| Light theme | what the palette doesn't name, such as a tile of the disk map, keeps its hue and is as strong as in the dark theme, only light: each part keeps its distance from the middle of the colour, and the middle turns over at 7/8 from white. Two parts of a colour keep their order, and grays stay gray | proved for `light_of` in `crates/draw`, as a formula. The order and the grays follow from it |
| Picture of commands | room grows and never shrinks, and a picture that is large enough stays as it is. A text of a command is a part of the texts | proved in `crates/draw` |
| Colours | a fill without a mark keeps the theme's colour at every strength | proved for `fill_colour` in `crates/draw` |
| Driver | each input reaches the program exactly once, and a list of inputs in its order | proved for `step` and `feed` in `crates/engine`, for any program |
| Driver | the timer of the animation runs exactly while an animation is active | proved in `crates/engine` |
| Driver | nothing is drawn again without a change, and the area that the program names is drawn again. If only the animation or the theme changed, the whole window is | proved in `crates/engine` |
| Driver | a user's input ends a running animation, and less motion ends it at once. The release of the button and a typed character end it only if the program says that something changed, so a click that starts a zoom doesn't end it when the button goes up | proved in `crates/engine` |
| Zoom | a program says only from which tile to which area, or back. A zoom starts at the value 0, where the window shows exactly the picture before. While it runs it only grows, or only shrinks. When its time is over there is none, so the window shows what `view` gives | proved for `step` and `moving` in `crates/engine`, for any program |
| Zoom | each colour lies between the two pictures. The one on top is mixed in by a weight from 0 to 255: it rises from 0 on opening and falls from 255 to 0 on going back, so no colour changes at once at the end | the weight is proved for `step` and `moving` in `crates/engine`. The mixing is `AlphaBlend` of Windows, which isn't proved |
| Zoom | with less motion no zoom ever runs and the marks are full, so the first frame after an input is what `view` gives. The click, back and the mark still work | proved for `step`, `moving` and `strength` in `crates/engine` |
| Zoom | another input ends it, and so does a change of the program's picture or of the colours. The window is told to keep the picture before when it starts, and to give it back when it ends | proved for `step` in `crates/engine`. That the window does it isn't proved |
| Messages | a message of Windows is the right input | proved for `input_of`, `class_of`, `screen_point` and `wheel_of` in `crates/engine` |
| Messages | the wheel counts in whole steps toward the person, and what is less than a step is kept, so small turns of a touch pad add up and none gets lost | proved for `turned` in `crates/engine` |
| Messages | a typed letter above `0xFFFF`, which Windows sends as two halves, comes as one character. A half with no other half and a control character don't come | proved for `typed` in `crates/engine`. That `shell` keeps the first half between the two messages isn't proved |
| Messages | a release of the button also comes when Windows takes the mouse away, as a point outside of every window | proved for `input_of`. That `shell` takes the mouse while the button is down isn't proved |
| Messages | a mouse that left the window is a move to a point outside of every window | proved for `input_of`. That `shell` asks Windows to say it isn't proved |
| Edge | `WM_DPICHANGED` gives the new DPI from the low word of `wparam` | proved for `dpi_of` in `crates/engine` |
| Edge | what Windows lends is given back: a handle, a font, a bitmap, the right to paint | the compiler refuses a program that forgets it, by the types in `crates/lent` |
| Password field | what is drawn depends only on the length of the text | proved in `crates/field` |

## Speed

A proof bounds the number of steps, and a measurement gives the time. Each part needs both.

| Part | Bound on the steps | State |
|---|---|---|
| List of elements | the next element that can have the focus takes at most one step for each element, Tab at most two. What is at a point and the drawing commands take exactly one for each element | proved in `crates/scene` |
| Window | Tab and a change of an element take at most two steps for each element. A click and the drawing commands take exactly one | proved in `crates/window` |
| Windows on top of each other | a click takes at most one step for each window, a key at most one for each window above the focused one | proved in `crates/layers` |
| Text field | a click takes at most one step for each letter before the caret and one more. Putting a letter in and taking it out are calls of `std`, which no bound counts | proved in `crates/field` |
| Layout of `n` items | each cut has `2 ^ looks <= 2 * n`. The whole layout takes at most `n + (n - 1) * (2 + log2 (2 * n))` steps: a sum for each item, then for each cut its round, its looks and one item. The item under the mouse takes at most `min(n - 1, log2 (depth bound))` cuts of `1 + log2 (2 * n)` steps. A search of the rectangles stops at the hit | proved in `crates/layout`. Counted: 100,000 equal sizes take 440,556 steps of 1,999,981, and 1,000 take 4,483 of 12,988. The bound is true but 3 to 5 times too large, and that of the item under the mouse up to 6 times |
| General layout | exactly `5 * nodes - 3` steps: one for each parent, three for each child and one for each node | proved in `crates/flow`, measured with `crates/gui_extremes`: about 7 ms for a million nodes |
| Text | encoding takes one step for each scalar, the letter ends at most one. The caret takes at most one for each letter before it and one more. Fitting takes at most one for each kept letter. Wrapping takes at most five steps for two letters, lines and looks together. Copies are calls of `std`, which no bound counts | proved in `crates/text`, measured with `crates/gui_extremes`: at a million letters, about 1 to 3 ms for encoding, 1 ms for the letter ends, 0.3 ms for fitting or for a click, 5 to 6 ms for wrapping and 1.5 ms for IME insertion, on a loaded machine |
| Zoom | a frame copies two bitmaps and mixes one in, so its time doesn't grow with the tiles | measured on a map of 2,000 tiles at 1264 x 761: keeping the picture before 8 to 9 ms once, the first frame 11 to 12 ms, each later one 3 to 4 ms. `crates/shell` has no proof |
| Long lists | visible rows take time only for the rows in the window | measured with `crates/gui_extremes`: a fixed 10-row window stays at about 0.09 µs while the list grows to a million rows, and a growing window takes about 0.56 ms |
| Item under the mouse | it goes down the tree of cuts, so it takes only the depth. For 100,000 points and 20 items: 725 µs before, 43 µs now | proved to be the right item |
| Depth of the tree of cuts | `2 ^ depth <= 2 * items * (2 * total + 1) ^ 2` for every input. It was 10,000 for 9,999 empty items and one of 1 byte, which overflowed the stack of the Rust version. Now a loop with at most 323 waiting halves does the work, and a million such items take 14 ms | proved in `crates/layout` |
| Window with 1,000 elements | Tab 0.9 µs, click 0.8 µs, list of drawing commands 1.6 µs. With 100,000 elements 4, 57 and 116 µs | measured with `crates/window_bench`, on Linux |
| App events | a click takes at most one step for each window, one for each element of the largest window and one for each letter of the longest text. Tab takes at most one for each window and two for each element of the largest window. A key, Backspace and Enter take at most one for each window | proved in `crates/app`, measured with `crates/gui_extremes`, on Linux |
| Text of a frame | `say` and `say_units` take one step for each byte or unit, `say_room` one for each unit from its mark, `say_number` two for each digit, `say_size` at most 23 | proved in `crates/draw` |
| Driver | a list of inputs takes one step for each, and those of the program's `update`. A frame takes those of `make_room` and `view` | proved in `crates/engine`, for any program |

## Memory

| Promise | How | State |
|---|---|---|
| Finding the element under the mouse takes no memory | `limited_to no_effects` | proved |
| A frame takes no new memory | the caller owns the buffers, and the frame's functions have `no_effects` | proved for the layout (`tile_into`), Tab, clicks and drawing a field |

A zoom keeps two bitmaps as large as the window, at 4 bytes a pixel: 7.7 MB at 1264 x 761 and 66 MB at 3840 x 2160. That is counted, not measured. The driver orders them back when the zoom ends, and a `Canvas` that isn't given back doesn't compile.

The program `crates/gui_extremes` measures it too, as a Linux program. At a million scalars, the text cases take 4.2 MB for encoding, 3.9 MB for the
letter ends, 3.9 MB for fitting, 23.8 MB for wrapping. IME insertion into a text of 16 million takes 125 MB. A new layout takes 31 MB:
32 bytes for each item, as its contract says.

## Renderer

The engine gives a list of drawing commands, and a renderer draws it. So the proved part doesn't know what draws.

| Renderer | Uses | When |
|---|---|---|
| GDI | the processor | first: the disk map has it already, and pictures can be compared pixel by pixel |
| Direct3D 11 | the graphics card | second: for animation, large windows and effects |

Calls to a renderer are calls to foreign code. Their contracts are assumptions, and nothing proves the driver. A fresh bench measured GDI at 5.5 ms against the 6.9 ms budget. So Direct3D is not needed yet. The two renderers were never compared.

## Calls without a contract

`crates/lent` calls these functions of Windows with no contract:

| For | Functions |
|---|---|
| Settings, paths and time | `RegGetValueW`, `GetFullPathNameW`, `FileTimeToSystemTime`, `SystemTimeToTzSpecificLocalTime` |
| Drawing and text | `CreateFontW`, `CreateCompatibleDC`, `CreateCompatibleBitmap`, `SelectObject`, `DeleteObject`, `DeleteDC`, `GetStockObject`, `GetTextExtentExPointW`, `SetDCBrushColor`, `SetTextColor`, `SetBkMode`, `FillRect`, `DrawTextW`, `BitBlt`, `AlphaBlend` |
| Window and input | `GetModuleHandleW`, `LoadCursorW`, `RegisterClassW`, `CreateWindowExW`, `ShowWindow`, `UpdateWindow`, `SetWindowPos`, `GetMessageW`, `TranslateMessage`, `DispatchMessageW`, `BeginPaint`, `EndPaint`, `InvalidateRect`, `GetDC`, `ReleaseDC`, `GetClientRect`, `GetWindowRect`, `ClientToScreen`, `ScreenToClient`, `WindowFromPoint`, `GetCursorPos`, `GetSystemMetrics`, `SetTimer`, `KillTimer`, `GetKeyState`, `SetCapture`, `ReleaseCapture`, `GetCapture`, `TrackMouseEvent`, `SystemParametersInfoW`, `GetDpiForWindow`, `SetProcessDpiAwarenessContext`, `QueryPerformanceFrequency`, `QueryPerformanceCounter` |
| Desktop | `DwmSetWindowAttribute`, `DwmGetColorizationColor` |

The port's `windows` crate, which loads a library and calls what `lent` names, is outside this list.

## Things that surprise

- A program that acts on Space takes both `Key::Space` and `Typed(32)`, as Windows sends both.
- `focus_into_view` of `list` counts from the start of the list. A list with a selection scrolls with `reveal`.
- After a click the window gives the mouse back, and Windows says that as "came up outside". A part that holds nothing
  has to ignore a release.
- `shell` drops `WM_MOUSELEAVE` while a button holds the mouse, or a dragged thumb would jump to the top.
- `WM_SETTINGCHANGE` has to be sent to a window, as Windows refuses to post it. A sent `WM_DPICHANGED` has to carry a
  rectangle: with 0 Windows delivers nothing to another process.
- Windows exports `ShouldAppsUseDarkMode` only by its number, so the theme is read from the setting `AppsUseLightTheme`.
- `flow::arrange_into` takes up to 9 nodes well. With 14 the build did not prove that the tree is well formed, so the
  gallery lays out its page block by block.
- The letter ends of a text come from Windows through `lent::Ruler`, which no theorem covers.
