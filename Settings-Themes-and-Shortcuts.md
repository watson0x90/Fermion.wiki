# Settings, Themes &amp; Shortcuts

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl-S` | Save the script |
| `Ctrl-O` | Open a script |
| `Ctrl-T` | Reload the script into the attached process |
| `Ctrl-,` | Open Settings |
| `Alt-C` | Clear Output |
| `Tab` (REPL) | Complete the name at the cursor |
| `Enter` / `Shift+Enter` (REPL) | Run the entry / new line |
| `↑` / `↓` (REPL, Output search) | Earlier / later entries; in the REPL, move through listed completions |
| `Esc` (REPL, while an entry runs) | Cancel the entry |
| Right-click an address | The address menu: copy, open in Memory or Disassembly, hook, watch, find its heap block |
| `Esc` (Output search, REPL completions) | Clear / dismiss |

On macOS use `Cmd` in place of `Ctrl`. `F5` and `Ctrl-R` are disabled on purpose: reloading the window would drop the session.

## Settings

Open **Settings** with the gear at the bottom of the rail, or with `Ctrl-,`. It is a dialog with six sections listed on the left; `Esc`, the close button or a click outside closes it. Changes apply as you make them and are remembered.

| Section | Setting | What it changes |
| --- | --- | --- |
| **Appearance** | Color theme | See [Themes](#themes). The arrow keys move from card to card and apply each as they go. |
| | Data font | The fixed-width text outside the editor and Output: addresses, hex dumps, tables, the status bar. |
| **Editor** | Font, font size | The script editor, 9 to 24 pixels. Hook handlers are shown two sizes smaller. |
| | Line spacing | Compact, normal or relaxed. |
| | Line numbers, minimap | Whether each is shown. |
| | Wrap long lines | How the editor starts; the **Wrap** button above the editor still switches it for the moment. |
| | Tab width | 2, 4 or 8 columns. A script that is already indented keeps its own. |
| | Show spaces and tabs | Never, in the selection, or always. |
| | Cursor | Line, block or underline. |
| **Output** | Font, font size, line spacing, cursor | The Output pane, and the detached Output window. |
| **Inspector** | Text size | Everything in the Inspector, in four sizes. |
| | Coverage records, Follow goes into, Memory watch | What each view starts with in a new session. |
| | Auto refresh every | How often **Auto** on Threads and Memory re-reads, 1 to 30 seconds. |
| **Session** | Catch child processes when Fermion starts | Whether that box is already ticked. |
| **Limits** | REPL entry may run for | 5 to 600 seconds (20). |
| | Recordings stop after | Coverage, a memory watch and heap tracking: 1 to 60 minutes (10). |
| | Coverage holds | 500,000 to 5 million distinct blocks (2 million). |
| | An exact memory watch counts | 50,000 to 2 million accesses (200,000). |
| | Heap tracking records, remembers | Up to 500,000 live blocks (200,000) and 200,000 freed ones (20,000). |

**Font size** has minus and plus buttons, which repeat while held. With the field focused the arrow keys step by one, `PageUp` and `PageDown` by two, and `Home` and `End` go to the limits. A number can also be typed.

**Fonts.** IBM Plex Mono is built in. The list also offers the common fixed-width fonts that are installed on this computer, and the system's own; **Another installed font...** takes any family by name. Fermion does not download fonts. A family that is not installed is said so and the built-in font is used; one that is not fixed-width works, with a warning that columns will not line up. The Editor and Output sections show a sample in the chosen font, size and spacing.

**Limits** apply to the next REPL entry or the next recording that is started. Higher ones cost the target memory and time. They are enforced outside the window, which cannot set one beyond the ranges above.

**Reset.** A dot marks a setting that differs from its default, and the section it is in; click the dot to put that one setting back. **Reset** *section* and **Reset everything** are at the bottom, and either can be undone for a few seconds. Resetting does not change the color theme.

Preferences are kept on this computer, in the window's own storage: they are not sent to the target, and a stored value that is not a valid choice is replaced by the default.

## Themes

The Appearance section has the color theme. There are 16, dark and light, each shown in its own colors, and each one restyles the whole app: editor, Output, panels and window frame. The default, Kuroir, is the original Fermion look. The choice is remembered.

![Settings, Appearance: the color themes](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-themes.png)

---

Next: **[Writing Scripts for Frida 17](Writing-Scripts-for-Frida-17)**.
