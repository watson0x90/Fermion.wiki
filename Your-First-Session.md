# Your First Session

1. Open the **Session** tab and leave **Device** on `local`. Your target is in the process tree there — **Filter** narrows it by name or PID.
2. Write a script in the **Editor**, for example:

   ```js
   // Log every file the process opens.
   const CreateFileW = Process.getModuleByName('kernel32.dll').getExportByName('CreateFileW');

   Interceptor.attach(CreateFileW, {
     onEnter(args) {
       console.log('CreateFileW  ' + args[0].readUtf16String());
     },
   });
   ```

3. Attach from the tree: hover your target's row and press **Attach**, or double-click it. Fermion attaches to the process and loads the editor's script; what it prints appears in **Output**.
4. Edit the script and press **Reload** (in the Editor toolbar, in the status bar, or `Ctrl-T`) to load the new version without detaching.
5. Press **Detach** in the status bar when you are done.

## Spawning a program

To start a program under Frida instead of attaching to a running one, fill in **Spawn new** in the Session tab (executable path and optional arguments). The process is started suspended, the script is loaded and your [hooks](Hooks) are placed, and then it is resumed, so everything is in place before its first instruction runs.

Arguments are separated by spaces; put quotes around one that contains spaces (`--file "C:\My Files\a.txt"`). **Options** adds:

| Option | Does |
| --- | --- |
| **Environment** | Variables for the program, one `NAME=value` per line, added to the environment it would get anyway. Lines starting with `#` are ignored. |
| **Working directory** | The directory the program starts in. |
| **Start suspended** | Leaves the program suspended after the script and hooks are in place. Add hooks, look around in the Inspector, then press **Resume** in the Session tab to let it run. |

## Catching child processes

**Catch child processes** (the toggle in the Session tab) holds any process the attached process starts, before it runs a single instruction. This is how you get into a helper, a sandboxed worker or an installer step that a program launches for you. Each caught child is shown in the Session tab with its command line, and waits for your choice:

- **Switch to it** moves the session to the child. The Editor's script is loaded and your hooks are placed while it is still suspended, and then it runs. Tick **Keep it suspended** to hold it until you press **Resume**, so you can add hooks or look around first. The process you were attached to carries on without Fermion.
- **Let it run** releases it untouched; the session stays where it is.

On Linux and macOS a program starts another in two steps: it first makes a copy of itself (fork), and the copy then replaces itself with the new program (exec). Fermion shows the first step as *copy of this process (fork)*, because at that point there is no command line yet. Switch to it and, when it starts the new program, the session follows it by itself: the new program is held at its first instruction, the script is loaded and the hooks are placed, and then it runs. Output names the program. The same happens when the process you are attached to replaces itself, as a wrapper script does. This needs catching to be on; with it off, the session ends there. It has been checked on Linux and not on macOS.

A caught child is never left frozen: switching the box off, detaching, or the session ending lets every one of them run. The setting is remembered, so the next session catches children too, and after a switch the child's own children are caught as well. Fermion has one session, so two processes cannot be instrumented at once.

## When a session ends

When a session ends, the Session tab says why (the process exited, you detached, the connection was lost) and offers to start it again; the status bar also lights a **session ended** cue you can click to jump there. **Spawn again** starts the same program with the same arguments and options. **Attach again** attaches to the same process if it is still there, or to the only process with the same name if the program was restarted; if several processes share the name it asks you to pick one.

---

Next: **[The Interface](The-Interface)** for the window layout, the editor, Output and the REPL.
