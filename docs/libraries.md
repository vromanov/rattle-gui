# The libraries

Each section lists the public functions of one library, what they ask for (`requires`) and what they promise
(`ensures`). The source says it exactly. A promise is part of the source, and the build proves it for every input. The
[README](../README.md#get-started) shows how to build.

To use a library, name it in your build file as `//crates/NAME`. The examples are lines of
[`examples/tour`](../examples/tour/src/main.rt), a program that calls each library and prints what came out:

```
coil exe examples/tour out/tour.exe
.\out\tour.exe
```

The tour itself has no proof, so it has to meet each "asks for" by itself. Most functions that loop return `Steps`, a
count of their loop rounds, so that a promise can bound it. A caller that doesn't care writes `.forget()` behind the
call.

| You want to | Library |
|---|---|
| write a program with a window | [engine](#engine), [shell](#shell), [draw](#draw) |
| place things | [layout](#layout), [flow](#flow) |
| use a ready part | [switch](#switch), [button](#button), [list and listbox](#list-and-listbox), [menu](#menu) |
| handle text | [field](#field), [text](#text) |
| keep focus and windows on top of each other | [scene](#scene), [window](#window), [layers](#layers), [app](#app) |
| move something over time | [animation](#animation) |

## engine

The loop of every program, as pure functions. Your program implements the trait `Program`: `update` takes an input,
`make_room` sizes the picture and `view` draws the state. The `Driver` passes inputs to it and says what the window has
to redraw.

```rust
let mut driver = Driver::new(false, palette);
let (_orders, steps) = driver.step(&mut program, Input::Pressed { x: 10, y: 10 });
let (drawn, steps) = engine::frame(&program, &mut picture);
```

| Function | Asks for | Promises |
|---|---|---|
| `Driver::new(reduced, palette)` | nothing | a driver with no animation running |
| `step(program, input)` | nothing | the program gets the input once. The orders follow from its answer |
| `feed(program, inputs)` | nothing | the program gets each input once, in order |
| `frame(program, picture)` | nothing | the picture shows the state, or `false` if no picture can be large enough |
| `moving()`, `strength()`, `palette()` | nothing | how a zoom stands, how strong a marked fill is (0 to 1000), the colours |
| `grown(tile, area, part)` | `area` holds `tile`, `part` is at most 1000 | the rectangle on the way from the tile to the area. It stays in the area and holds the tile |
| `join(first, second)` | nothing | two window orders as one |

An `Input` is a mouse move, press or release, a wheel turn, a typed character, a right click (`Asked`), a `Key`, a new
size, a new theme, the wish for less motion, a `Tick` of time, or news from a thread of yours. A `Key` is Tab, Shift+Tab,
Enter, Backspace, Escape, Space, an arrow, Home, End, Page Up, Page Down, Delete or F5.

`engine::messages` turns messages of Windows into inputs, also as pure functions.

```rust
let click = engine::messages::input_of::<News>(engine::messages::WM_LBUTTONDOWN, 0, 20 + 30 * 65536, false, 96, 0);
let (whole, rest) = engine::messages::turned(0, -240);      // 2 steps toward you, rest 0
```

| Function | Asks for | Promises |
|---|---|---|
| `input_of(message, wparam, lparam, is_shift, dpi, passed)` | nothing | the input that a message is, or nothing |
| `class_of(message, wparam)` | nothing | what the window has to do with a message |
| `turned(rest, distance)` | a small rest and distance | whole wheel steps and the new rest, so small turns add up and none gets lost |
| `typed(unit, waiting)` | nothing | a character from one or two UTF-16 units |
| `wheel_of`, `screen_point`, `dpi_of` | nothing | the numbers that a message packs |

## shell

The window. It opens it, turns Windows' messages into inputs, draws the picture with GDI and runs the timers. It calls
Windows, so it has no proof and no promise.

```rust
shell::run("A button", app, |_: &App| -> Option<News> { None });      // from examples/click
```

| Function | What it does |
|---|---|
| `run(title, program, news)` | opens a window and returns when it is closed. `news` is asked every 100 ms |
| `run_as(title, theme, program, news)` | the same, with the dark or light colours in place of Windows' setting |
| `run_taking(title, theme, program, news)` | the same, and `news` can change the program |

## draw

A frame is a list of fill and text commands in a `Picture` that you keep. A renderer draws it.

```rust
picture.fill(Rect { x: 0, y: 0, width: 200, height: 100 }, draw::BACKGROUND, draw::BACKGROUND);
let from = picture.texts.len();
picture.say(b"Used: ").forget();
picture.say_size(1_048_576).forget();                                 // "Used: 1.0 MB"
picture.write(Rect { x: 8, y: 8, width: 184, height: 20 }, Style::Caption, from);
```

| Function | Asks for | Promises |
|---|---|---|
| `Picture::new(commands, texts)` | nothing | an empty picture with that room |
| `hold(commands, texts)` | nothing | at least that room, which never shrinks |
| `clear()` | nothing | no commands and no text, the same room |
| `fill(area, colour, unmarked)` | room for a command | adds one fill |
| `write(area, style, from)` | room for a command, `from` within the text | writes the text added since `from` |
| `say`, `say_units` | room for the text | adds it |
| `say_number`, `say_count`, `say_size` | room for 20, 26, 26 units | adds digits, digits with commas, or a size such as `1.0 MB` |
| `say_room(from)` | room for what is taken | adds what stands in the working buffer `room` |
| `palette(theme, accent)` | nothing | the colours of the dark or light theme with an accent colour |
| `colour`, `background`, `foreground`, `hint`, `light_of` | nothing | the colour that a theme shows |
| `mix`, `fill_colour` | strength at most 1000 | a colour between two, part by part |
| `is_dark(status, light)` | nothing | what Windows' theme setting means. A missing value is dark |
| `look_of(style)`, `font_pixels(large, dpi)` | nothing | how a style is written, and the letter height at a screen scale |

The proofs of `draw` also check that each text of the palette has a contrast of at least 4.5 to its ground, in both
themes.

## layout

Cuts a rectangle into one tile for each size, as large as its share.

```rust
let (rects, steps) = layout::tile(&[3, 1], 400, 100);       // widths 300 and 100
let (hit, steps) = layout::find(&rects, 350, 50);           // Some(1)
```

| Function | Asks for | Promises |
|---|---|---|
| `tile(sizes, width, height)` | nothing | one tile each, in order, inside, none overlaps, no gap, each cut by weight |
| `tile_into(sizes, width, height, sums, out)` | `sums` one longer than `sizes`, `out` as long | the same, and takes no memory |
| `tile_with_sums(...)` | the same | the same, and `sums` is ready for `find_down` |
| `find(rects, x, y)` | nothing | the first rectangle with the point, or nothing |
| `find_down(sums, count, width, height, x, y)` | the sums of `tile_with_sums` | the same item, found down the cuts |
| `holds`, `shrunk`, `indented`, `share`, `point` | `share`: the parts add up below 2^128 | small operations on rectangles |

## flow

Rows and columns with margins, gaps, smallest sizes and weights. The elements are one flat list, each parent before its
children, and the children of a parent lie side by side.

```rust
let root = flow::Node { direction: flow::Direction::Row, gap: 10, margin: 10, first_child: 1, child_count: 2, ..leaf };
flow::arrange_into(&nodes, outer, &mut places).forget();    // 430 wide: widths 100 and 300
```

| Function | Asks for | Promises |
|---|---|---|
| `arrange_into(nodes, outer, out)` | a well formed tree, a place for each node | each child in its parent, in order, none overlaps, each gets its minimum or its share. Too little room is said in `overflow`. Exactly `5 * nodes - 3` steps |

## switch

Two halves side by side, one of which is on.

```rust
switch.place(Some(Rect { x: 0, y: 80, width: 160, height: 32 }));
let (_answer, steps) = switch.click(120, 90);       // the right half is on now
```

| Function | Asks for | Promises |
|---|---|---|
| `new()`, `place(area)` | nothing | not shown, or at that place |
| `click(x, y)`, `press()` | nothing | the exact state after it. `turned` only if the other half is on now |
| `set(half)` | `half` is 0 or 1 | that half is on. `true` if it wasn't |
| `step(back)`, `blur()` | nothing | the focus goes from half to half, then leaves. `true` means draw again |
| `on()`, `focus()`, `area()`, `half(x, y)` | nothing | what is on, what has the focus, the place, the half at a point |
| `draw(first, second, picture)` | room for 6 commands and both labels | exactly its two halves with their labels |

## button

A button and a checkbox. Both act when the left mouse button comes up over them after it went down over them, and on
Enter or Space when they have the focus.

```rust
button.down(10, 10);
let answer = button.up(10, 10);                     // answer.activated is true
button.draw(b"Save", &mut picture).forget();
checkbox.down(10, 50);
checkbox.up(10, 50);                                // checkbox.checked() is true
```

| Function | Asks for | Promises |
|---|---|---|
| `new()`, `place(area)`, `set_enabled(on)` | nothing | a disabled or hidden one lets go of the mouse and the focus |
| `moved`, `down`, `up`, `step`, `blur` | nothing | the exact state after each. "Draw again" exactly when the look changes |
| `up(x, y)` | nothing | used only if it was held and the point is on it |
| `press()` | nothing | Enter or Space use it only with the focus. A checkbox ticks or clears |
| `Checkbox::set(ticked)` | nothing | sets the tick |
| `look()`, `same(other)`, `area()`, `focused()`, `reached(x, y)` | nothing | what one sees, and what it is |
| `Button::draw(label, picture)` | room for 3 commands and the label | exactly those commands |
| `Checkbox::draw(label, picture)` | room for 4 commands and the label and 1 unit | exactly those commands |

## list and listbox

`list` is the scrolling of a long list, without pixels. `listbox` is the ready part: rows, a selection and a bar to drag.
It holds no row. It knows how many there are and which are seen, and your program writes each seen label.

```rust
let state = list::new(1_000_000, 6);
let state = list::key(state, list::ScrollKey::End);
let (rows, steps) = list::visible_rows(state);                      // 6 rows, from 999994
rows.place(Some(Rect { x: 0, y: 0, width: 160, height: 150 }), 24, 6);
rows.resize(1_000_000);
rows.down(10, 30);                                                  // selects row 1
```

| Function of `list` | Asks for | Promises |
|---|---|---|
| `new`, `scroll_to`, `bar`, `max_offset` | nothing | a position that stays within the list |
| `shorten(state, total)` | not longer than before | the position stays valid |
| `wheel`, `key` | a valid state | the exact new position |
| `reveal(state, row)` | a row of the list, a window of at least 1 | that row is seen, and nothing moves if it was |
| `focus_into_view(state, row)` | the same, and a valid state | that row is seen, counted from the start |
| `visible_rows(state)` | nothing | only the rows of the window, one step for each |

| Function of `ListBox` | Asks for | Promises |
|---|---|---|
| `new()`, `place(area, row, most)`, `resize(total)` | nothing | the place, the row height, the most rows, the number of rows |
| `moved`, `down`, `up`, `wheel`, `key`, `step`, `blur` | nothing | the exact state after each. "Draw again" exactly when the look changes |
| `selected()`, `press()` | nothing | the selected row, and the row that Enter uses |
| `shown()` | nothing | the first seen row and their number, within the list and `most` |
| `frame(picture)` | room for 6 commands | the edge, the grounds and the bar |
| `label_area(i)` | nothing | where your program writes the label of row `i`, inside the list |

The ring around a list takes a few pixels at each edge. Six rows of 24 pixels need a height of 150.

## menu

A menu that opens at a point of a window, with up to 8 items. It holds no label. No window of this repository shows it yet.

```rust
menu.open(window, 630, 470, 120, 24, 3, able, true);    // at the corner of a 640 x 480 window
menu.key(list::ScrollKey::Down);                        // skips the item that can't be chosen
let answer = menu.press();                              // chosen: Some(2)
```

| Function | Asks for | Promises |
|---|---|---|
| `place(window, x, y, width, row, count)` | the window fits in `u32` | the menu lies inside the window |
| `open(window, x, y, width, row, count, able, keyed)` | the same | opened there. Opened by a key, the first usable item is lit |
| `moved`, `down`, `up`, `key`, `press`, `close` | nothing | the exact state after each, and one choice for one click or key |
| `frame(picture)` | room for 3 commands | the edge and the grounds, nothing while closed |
| `label(i)` | nothing | where to write the label of item `i`, and in which style |

## field

A line of text with a caret, a limit and a password mode. It keeps Unicode characters.

```rust
let mut name = field::Field::new(false, 32);
name.move_to(3);                                    // "Helo", caret before the o
let added = name.insert('l' as u32);                // "Hello", 5 characters
```

| Function | Asks for | Promises |
|---|---|---|
| `new(password, limit)` | nothing | an empty field |
| `insert(character)` | nothing | puts it at the caret. A full field gives it back and stays |
| `erase()` | nothing | takes the character before the caret and gives it back |
| `move_to(position)`, `place(offset, ends)` | `place`: one end for each character | moves the caret, to the nearest border for a click |
| `draw(out)` | `out` as long as the text | the text, or only dots for a password |
| `take_text()`, `caret()`, `len()` | nothing | the text, the caret, the length |
| `insert_and_erase`, `erase_and_insert` | nothing | nothing changes. They exist to prove that each undoes the other |

## text

Text as Unicode characters. Windows' fonts are proportional, so your program measures where each letter ends, and the
functions take those ends.

```rust
let (ends, steps) = text::Ends::of(&letters, &units);       // "A long name", 8 pixels a letter
let (fit, steps) = text::fit(&letters, &ends, 56, 12);      // "A lon…"
let (lines, steps) = text::wrap(&letters, &ends, 56);       // 2 lines
```

| Function | Asks for | Promises |
|---|---|---|
| `Ends::of(text, units)` | nothing | the letter ends, or nothing if the numbers don't fit the text or fall |
| `fit(text, ends, place, ellipsis)` | one end for each letter | the whole text, or the longest beginning that fits with the ellipsis |
| `wrap(text, ends, place)` | the same | lines that lose and repeat no letter, broken after a space if they can |
| `Ends::caret_at(offset)`, `place(caret)`, `len()` | `place`: a caret within the text | the nearest border for a click, and where a border is |
| `encode(text)` | valid characters | UTF-16 units, a pair above `0xFFFF` |
| `utf16_len(c)` | nothing | how many units a character takes |
| `select_at`, `select_key`, `clipboard` | positions within the text | a selection that stays inside, and its text |
| `ime_insert(text, caret, committed)` | valid characters | inserts what an input method committed, and splits no pair |
| `whole(text)` | nothing | a copy of the text |

## scene

What a window shows, as a list with depths.

```rust
let mut elements = scene::Scene::new();
elements.add(ok);
elements.add(cancel);
let (hit, steps) = elements.top_at(100, 10);        // Some(1)
```

| Function | Asks for | Promises |
|---|---|---|
| `add(node)` | nothing | adds it, and refuses only a node with no possible parent |
| `top_at(x, y)` | nothing | the element that one sees at a point |
| `first_active`, `last_active` | nothing | where the focus can go |
| `after(focus)` | a focus within the list | the next element that can have the focus |
| `draw(focus, out)` | a place for each node | each element that one sees, once, in order |
| `set_visible`, `set_enabled`, `node(i)`, `len()` | an index within the list | changes or reads one element |

## window

A `Scene` with a focus.

```rust
let mut dialog = window::Window::new(elements);
let (_answer, steps) = dialog.update(window::Event::Tab);
let (answer, steps) = dialog.update(window::Event::Press);     // pressed: Some(0)
```

| Function | Asks for | Promises |
|---|---|---|
| `update(event)`, `click(x, y)`, `tab()` | nothing | the focus is always on a usable element. "Draw again" exactly when something changed |
| `step(back)`, `focus_on(i)`, `blur()` | nothing | moves the focus, for a window that is part of a larger one |
| `set_visible(i, on)`, `set_enabled(i, on)` | an index within the window | the focus stays where it can, else goes on |
| `draw(out)` | a place for each element | the commands for what one sees |
| `focus()`, `len()`, `node(i)` | `node`: an index within the window | what there is |

## layers

Windows on top of each other, the lowest first. While a modal window is open, nothing beneath it gets an event.

```rust
let (outside, steps) = layers::clicked(&layers, 10, 10);    // beside the modal window: None
```

| Function | Asks for | Promises |
|---|---|---|
| `clicked(layers, x, y)` | nothing | the topmost window at the point, never one beneath a modal one |
| `typed(layers, focus)` | a focus within the list | the window that gets the keys |

## app

Windows on top of each other with text fields in them. An element names its field by its `id`, and `u32::MAX` means none.

```rust
let mut app = app::App::new();
let main = app.add_window(layers[0], window::Window::new(elements));
let (answer, steps) = app.update(app::Event::Click { x: 10, y: 10 }, &[]);
```

| Function | Asks for | Promises |
|---|---|---|
| `new()`, `add_window`, `add_field` | nothing | returns the number of what was added |
| `update(event, ends)` | nothing | the event goes to exactly one element, or none. `ends` holds the letter ends of each field |
| `close_top()` | nothing | closes the top window. The focus stays in a window that is left |
| `len()` | nothing | the number of windows |

No window of this repository uses `app`, `layers`, `field` or `text` yet.

## animation

How far something is by the clock. A slow frame makes it coarser and never longer.

```rust
let fade = animation::new(false, 300);
let fade = animation::update(fade, animation::Event::Passed(150));
let value = animation::value(fade);                 // 500 of 1000
```

| Function | Asks for | Promises |
|---|---|---|
| `new(reduced, lasts)` | 1 to 10,000 ms | at its start, or at its end with reduced motion |
| `update(state, event)` | a valid state | time moves it on, a user event finishes it |
| `value(state)` | a valid state | the share of its time that has passed, 0 to 1000 |
| `is_running(state)` | nothing | whether time still moves it |

## lent

The calls of Windows that `shell` is made of: screens, fonts, bitmaps and the letter ends (`Ruler`). It has no proof. What
Windows lends, such as a handle, is a value that the compiler doesn't let you forget to give back.
