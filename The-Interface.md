# The Interface

The window, the script editor, the Output pane, and the REPL.

## The window

| Area | What it is for |
|---|---|
| **Title bar** | Drag to move the window; minimize, maximize and close on the right. |
| **Rail** (far left) | Switches the toolbox tab, and opens the Frida API reference, About and Settings. The top button expands it to show labels. |
| **Toolbox** (centre) | Tabs: **Editor**, **REPL**, **Hooks**, **Graph**, **Session**, **Inspector**. The **Session** tab holds the device and target pickers, Spawn new, and the live-session controls (see [Session](Inspector#session)). |
| **Output** (right) | Everything the script prints, with filters and search. Can be detached into its own window. |
| **Status bar** | Device, attached PID, whether a script is loaded, trace on/off, message count, and the **Reload** and **Detach** buttons. A cue lights here when a caught child, a suspended process or an ended session needs you; click it to open the Session tab. |

## Editor

The Monaco editor with Frida's type definitions loaded, so you get completion, signatures and inline documentation for the Frida API as you type.

The toolbar shows the script's file name (hover for the full path), with a dot beside it while there are unsaved changes. A script that has never been saved is `untitled.js`.

- **Open** (`Ctrl-O`) and **Save** (`Ctrl-S`). The first save asks where; after that, Save writes back to the same file. **Save as** always asks.
- **Recent** (the clock) lists the last ten scripts you opened or saved. A file that has since been deleted is reported and dropped from the list.
- Opening a file while there are unsaved changes asks before discarding them.
- **Reload** loads the editor's current text into the attached process. A script that fails to load (a syntax error, say) is reported in Output.
- **Wrap** toggles line wrapping.

Saving the Output log or a graph does not change which file the script is saved to.

### TypeScript

A script saved with the extension `.ts` is TypeScript. The Editor toolbar then shows **TypeScript** beside the file name.

```ts
interface Found { name: string; base: NativePointer }

const first: Found = Process.enumerateModules().map((m): Found => ({ name: m.name, base: m.base }))[0];
console.log(first.name + ' is loaded at ' + first.base);
```

Each time the script is loaded (attach, spawn, Reload) Fermion compiles it to JavaScript with Frida's built-in compiler and checks its types against Frida's own definitions. Output says `TypeScript compiled, types checked`. A script with a type error or a syntax error is not loaded: Output gives the line and the message, and on Reload the script that was running stays in place. Imports of [packages](#packages) work the same as in JavaScript.

Things to know:

- The language goes by the file name. A script that has not been saved, or is saved as `.js`, is loaded as JavaScript exactly as written, so save it as `.ts` first (**Save As**).
- The REPL and hook handlers are JavaScript.

### Packages

A script can import npm packages:

```js
import fs from 'frida-fs';

console.log(fs.readdirSync(Process.getTmpDir()).length + ' files in the temp directory');
```

**Packages** in the Editor toolbar manages them:

- The list at the top shows what is installed. **Import** adds the import line to the top of your script; the bin removes a package.
- **Search** lists packages published for Frida (the Java, ObjC and Swift bridges among them). Any other npm package can be installed by typing its exact name, optionally with a version (`is-number@7.0.0`); it is then offered as the first result.
- **Install** asks you to confirm, because a package's code runs inside the processes you instrument. Only install packages you trust.

When a script contains an `import` (or `export`), Fermion compiles it together with its packages into one bundle before loading it, and says so in Output. A script that does not compile is not loaded: the message gives the line and, for a missing package, its name, and on Reload the script that was running stays in place. Errors thrown later, while the script runs, still point at the lines of your own script. A script with no imports is loaded exactly as written, as before.

Things to know:

- Packages are kept in Fermion's data folder (`packages` beside `workspace.json`), not next to your script, and are shared by every script.
- Installing uses Frida's own package installer and, where that fails, the `npm` on your machine. On Windows Frida's installer currently fails, so Node.js with npm needs to be installed there. Install scripts that a package declares are never run.
- Compiling uses Frida's built-in compiler. Types are not checked.
- The REPL and hook handlers do not see packages; they are for the script in the Editor.

## Output

Output shows what your script produces, coloured by kind:

| Chip | Comes from |
|---|---|
| **LOG** | `console.log` / `console.info` / `console.debug` |
| **WARN** | `console.warn` |
| **ERR** | `console.error`, and errors thrown by the script |
| **MSG** | `send(...)` payloads (objects are pretty-printed) |
| **STATUS** | Fermion's own lines: attach, reload, detach reason |

- Click a chip to hide or show that kind. Hidden lines are kept and come back when you turn the chip on again.
- **Search** starts as you type and highlights the first match. `Enter` goes to the next match and `Shift+Enter` to the previous one; `Esc` or the × clears it. The `.*` button switches between regex and plain-text search. `↑` / `↓` in the search box recall earlier searches, which are remembered between sessions.
- The four buttons at the top right are **detach**, **follow tail** (keep the newest line in view), **clear** (`Alt-C`) and **save** (write the output to a text file).
- The last 5,000 lines are kept.

### Detaching Output

The detach button moves Output into its own window, which is useful on a second monitor; the toolbox then takes the full width of the main window. Dock it again with the dock button in that window, by closing that window, or with the "Output detached · dock" link in the main window's status bar. History, filters, the follow setting and the colour theme carry over both ways.

![The Output pane detached into its own window](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-output-window.png)

## REPL

A `frida>` prompt that evaluates JavaScript in the attached process.

![The REPL: a result, help for a function, and Tab completion](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-repl.png)

- `Enter` runs the entry; `Shift+Enter` adds a line. `↑` / `↓` recall earlier entries.
- A result that is an object or an array is shown as a tree. The top level is open; each object or array inside it is one line (`Object {name: "ntdll.dll", base: 0x7ff…, …}`) that opens when clicked. A container lists its first 100 entries and says how many more there are. Output still gets the whole result as printed text.
- A pointer in a result is an address: click it (or right-click) for the [address menu](Inspector#the-address-menu), to open it in Memory or Disassembly or to hook it.
- `Tab` completes the name at the cursor: a global (`Proc` → `Process`) or a member (`Process.enumerateMod` → `Process.enumerateModules`). When several names fit, the part they share is filled in and the choices are listed: keep typing, click one, or move through them with `↑` / `↓` and accept with `Enter` or `Tab`.
- `help` explains the prompt and lists the Frida APIs available in the target. `help Process` shows Frida's documentation for it and the members that exist in this process; `help Process.enumerateModules` shows the full signature and description. `?Process` works too. The text is Frida's own, taken from its type definitions at build time.
- Results are printed as JSON where that makes sense, and Frida values such as `NativePointer` print as themselves. Entries and results are also copied to Output; help text is not.

Things to know:

- The REPL runs in **its own scope**, separate from the script in the Editor. It cannot see that script's variables, and it keeps its own across script reloads.
- Only `var` declarations (and assignments to undeclared names) persist between entries. `let` and `const` do not.
- A running entry can be stopped with **Cancel** (or `Esc`), and one that has not finished after **20 seconds** (adjustable in [Settings](Settings-Themes-and-Shortcuts)) is abandoned automatically. Either way the REPL is restarted, which clears its variables. A busy loop may keep running in the target until you detach.
- Completion only follows plain dotted names. It will not complete after a call or an index (`foo().ba`, `arr[0].x`), because that would mean running your code just to make suggestions.

---

Next: **[Hooks](Hooks)** to hook functions without writing a script.
