# Hooks

Hook functions in the attached process without writing a script.

1. Type part of a function name and press **Find**. `module!function` narrows it to one module, and `*` matches anything (`kernel32!CreateFile*`). An address (`0x7ff…`) or `module!0x1a2b` names one exact place.
2. Choose where to look:

   | Search in | Finds |
   | --- | --- |
   | **Exports** | Functions that modules export. |
   | **Imports** | Functions a module imports. Here the module in `module!function` is the one doing the importing, so `app.exe!*` lists everything `app.exe` calls in other modules. |
   | **Debug symbols** | Functions named in debug symbols, exported or not. |

3. Press **Hook** on a result, or **Add all** for every result listed (50 at a time).

Each hook is a row with a switch, its state, and how many times the function has been called. Select a hook to see two views:

- **Calls** lists what the hook logged: the time, the thread, `→` on entry and `←` on return, indented by call depth. Click a line to see where the call came from. Callers inside a module are named; addresses that belong to no module (JIT code, or values the unwinder mistook for return addresses) are counted on one line. **All hooks** shows every hook's lines together, and **Output** chooses whether the lines are also printed in the Output pane as `[hook] name -> …`.
- **Handler** is the JavaScript that runs for that hook. Change it and press **Apply** (`Ctrl-Enter`); the new handler is used from the next call, and one that does not compile is rejected while the hook carries on with the old one. The handler is edited in the same editor as scripts: syntax errors are underlined as you type, and Frida's API (`Process.`, `Memory.`, `ptr(...)` and the rest) is completed. `args` and `retval` are not typed, so their methods are not offered.

A new hook starts with a handler that prints the first four arguments and the return value:

```js
({
  onEnter(log, args) {
    log('(' + args[0] + ', ' + args[1] + ', ' + args[2] + ', ' + args[3] + ')');
  },
  onLeave(log, retval) {
    log('=> ' + retval);
  }
})
```

`log(…)` adds a line to Calls. `args[n]` and `retval` are pointers, so read what they point at (`args[0].readUtf16String()`, `retval.toInt32()`), and `retval.replace(x)` changes what the function returns. `this` is shared between `onEnter` and `onLeave`, so a value saved on entry is there on return. Everything in the [Frida API](https://frida.re/docs/javascript-api/) is available.

## Presets for Windows programs

**Add a preset…**, beside the search box, places a ready-made set of hooks in the attached process. Each hook comes with a handler that already decodes the arguments, so you get a readable log without writing anything:

| Preset | What it shows |
| --- | --- |
| **Files** | Files and directories opened, created, deleted and renamed: `CreateFileW("C:\Users\me\a.txt", GENERIC_READ, OPEN_EXISTING) = handle 0x1a4` |
| **Registry** | Keys opened and created, values read, written and deleted, with the root named (`HKLM`, `HKCU`) and string and number values shown. |
| **Processes and injection** | Programs started (with the command line), processes opened (with the access asked for), memory allocated and written in another process, remote threads, libraries loaded. |
| **Network** | Name lookups, connections with address and port, and HTTP requests made through WinHTTP and WinINet. |
| **Driver requests (IOCTLs)** | Every control request sent to a driver or file system, with the control code taken apart (device, function, method, access) and the start of the input buffer. |
| **Named pipes** | Pipes the program creates as a server (name, direction, instance limit, whether it set security) and waits on as a client. |
| **RPC** | Remote procedure calls made and served, with the interface id and procedure number. Search for the interface id to find which service it is. |

Things to know:

- The hooks go on the functions most code ends up in (`kernelbase.dll` where Windows forwards there, `ntdll.dll` for driver requests, `rpcrt4.dll` for RPC), so calls made through `kernel32.dll` or `advapi32.dll` are seen too.
- A function whose module is not loaded yet is skipped, and the line under the search box says which. A program that has not used the network yet may not have `winhttp.dll` loaded: add the preset again later. Adding a preset twice never adds a hook twice.
- A preset hook is an ordinary hook. Open its **Handler** to see how the arguments are read, and change it: log more, filter by path, or replace a return value.
- Programs that call the kernel directly, without going through these functions, are not seen by them.
- The presets are for Windows targets. On another system none of the functions exist and nothing is added.
- They work in 64-bit and 32-bit programs. A 32-bit program has fewer RPC entry points, so the RPC preset places 2 hooks there, not 5.

## How hooks behave

- Hooks live in their own helper script, so reloading or changing the script in the Editor does not remove them.
- Hooks are remembered by module and offset. After a detach they wait, and are placed again when you attach, including to a new run of the program where the module sits at a different address.
- Hooks are saved automatically, with their handlers and switches, and are there when Fermion is opened again. A hook whose module is not loaded in the process you attach to is shown as *not placed*.
- Hooks and bookmarks are kept as one set per program, named after it (`notepad.exe`). Attaching to or spawning a program brings its set in and puts the one that was showing away; Output says which set is in use. **Set**, at the top of the Hooks tab and of Inspector → Bookmarks, shows the set and lets you pick another, for example to use the hooks you made for one program on another. Picking a set during a session takes the old set's hooks out of the process and places the new one's. **General** is the set used before any program has been attached to; hooks and bookmarks saved by Fermion 2.1 and earlier are there. Moving the session to a child process keeps the set you are on.
- A hook on a very busy function cannot flood Fermion: lines are delivered in batches of at most 200 every 100 ms, and the rest are counted as *dropped*. The call count stays exact. Switching **Callers** off in the Handler view makes a busy hook much cheaper.
- A handler that throws is reported as a red line, and the target carries on.
- There can be up to 200 hooks.

---

Next: **[Inspector](Inspector)** for the process tree and the views of a running target.
