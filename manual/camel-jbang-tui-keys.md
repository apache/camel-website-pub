# Camel TUI Keyboard Shortcuts

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The keys of the Overview, Log, Timeline, Routes, Endpoints, Inspect and Errors tabs. In the TUI, press `F1` to see the keys of the tab you are on.

The keys of the Source and Diagram tabs are on the [Source Editor](camel-jbang-tui-source-editor.md#_keyboard_shortcuts) and [Diagram](camel-jbang-tui-diagram.md#_keyboard_shortcuts) pages, and the global keys on the [Camel TUI](camel-jbang-tui.md#_keyboard_shortcuts) page.

## Overview Tab

 
| Key | Action |
| --- | --- |
| `v` | About the selected integration, or the Integrations table |
| `Up/Down` | Select a line (About) or a row (Integrations) |
| `Enter` | About: open the selected route on the Diagram, or the endpoint on the Endpoints tab; Integrations: open the integration on the tab of the _Select Tab_ setting |
| `+` / `-`, `Left/Right` | About: zoom the strips of What happened (5, 2 or 1 minutes) and move the zoomed window |
| `4` | Open the Timeline |
| `r` / `s` | About: open the README, or the summary of the project |
| `f` | Browse the files of the selected integration |
| `Tab` | Integrations: switch between the integrations and the infrastructure services |
| `d` | Integrations: show the details of the selected infrastructure service |
| `t` | Integrations: top mode, the processing times of each integration |
| `a` | Integrations: the sparkline of all integrations, the selected one, or none |
| `s` / `S` | Integrations: cycle the sort column / reverse it |

## Log Tab

 
| Key | Action |
| --- | --- |
| `Up/Down`, `PgUp/PgDn`, `Home/End` | Scroll the log (scrolling up pauses it) |
| `Space` / `f` | Pause or resume following the newest lines (`End` resumes too) |
| `c` | Next view: compact, wide, wide collapsed |
| `w` | Toggle word wrap |
| `/` | Find a text; `n` / `N` next and previous match |
| `h` | Highlight a word |
| `l` | Change the log level of the integration |
| `Shift+F8` | Fix with AI the ERROR on the screen |
| `Esc` | Clear the find, or back |

## Timeline Tab

 
| Key | Action |
| --- | --- |
| `Up/Down` | Select a route for the detail, or an exchange in the list |
| `w` | The window: 1, 2 or 5 minutes |
| `Space` | Pause or resume |
| `Left/Right` | Paused: move the cursor a second |
| `Shift+Left/Right` | Paused: go back and forth in the 5 minutes kept |
| `Enter` | The exchanges of the second at the cursor, then the selected exchange in detail |
| `Esc` | Close the exchange, then the list, then follow now again |
| `Shift+F8` | Explain with AI what happened |

## Routes Tab

 
| Key | Action |
| --- | --- |
| `Up/Down` | Select a route |
| `Enter` | Open the route diagram (the keys of the [Diagram](camel-jbang-tui-diagram.md#_keyboard_shortcuts) tab apply there) |
| `p` / `P` | Stop or start the route / suspend or resume it |
| `c` | Show the source of the route |
| `n` | Descriptions or ids of the routes |
| `t` | Top mode |
| `s` / `S` | Cycle the sort column / reverse it |
| `Shift+F8` | Fix with AI a route whose exchanges fail, or explain where its time goes |

## Endpoints Tab

 
| Key | Action |
| --- | --- |
| `Up/Down` | Select an endpoint |
| `f` | Filter: all, remote, remote and stubbed |
| `d` | The chart, or the documentation of the endpoint’s options |
| `w` | The WSDL of a `cxf` endpoint, and back |
| `a` | The chart of all endpoints, the selected one, or none |
| `Tab`, `PgUp/PgDn` | Move to the documentation or WSDL, and scroll it |
| `!` | Chaos rules for the endpoint, when chaos is on |
| `s` / `S` | Cycle the sort column / reverse it |

## Inspect Tab

 
| Key | Action |
| --- | --- |
| `Up/Down` | Select an exchange, or a step (also in the diagram replay) |
| `Enter` | View the exchange in detail |
| `Tab` | Switch focus between the table and the detail panel |
| `b` / `h` / `p` / `v` | Toggle body / headers / properties / variables |
| `w` | Toggle word wrap |
| `g` | Toggle waterfall view |
| `d` | Toggle diagram replay mode |
| `+` / `-`, `z` | Zoom the replay diagram in or out, or fit it to the screen (the zoom of the Diagram tab, see [Zoom and Folding](camel-jbang-tui-diagram.md#_zoom_and_folding)) |
| `i` | Diagram replay: the size of the info panel (narrow, wide, full) |
| `n` | Toggle description labels |
| `t` | Try the message of the step in the [Transform](camel-jbang-tui-testing.md#_transform) tab |
| `r` | [Record](camel-jbang-tui-observe.md#_recording_messages) the messages of the route for a replay, or stop the recording |
| `f` | Follow the last completed message, or keep the one shown |
| `s` / `S` | Live tracing: cycle the sort column / reverse it |
| `Left/Right`, `PgUp/PgDn` | Scroll sideways, or a page |
| `Esc` | Back to the list, or back one route in the diagram |
| `F5` | Refresh / clear traces |

## Errors Tab

 
| Key | Action |
| --- | --- |
| `Up/Down` | Select an error, or a step in the diagram |
| `Enter` | View the error in detail |
| `[` / `]` | The older or newer kept exchange of the selected kind of error |
| `d` | Toggle the diagram of the failed exchange |
| `i` | Diagram: the size of the info panel (narrow, wide, full) |
| `b` / `h` / `p` / `v` | Toggle body / headers / properties / variables |
| `w` | Toggle word wrap |
| `t` | Try the failed message in the [Transform](camel-jbang-tui-testing.md#_transform) tab |
| `!` | A chaos rule that makes the same error again, when chaos is on |
| `Shift+F8` | Fix with AI (explain, for an error a chaos rule made) |
| `s` / `S` | Cycle the sort column / reverse it |
| `PgUp/PgDn`, `Home/End` | Scroll the detail panel |
| `Esc` | Back to the list, or back one route in the diagram |