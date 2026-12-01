# FAQ &amp; Troubleshooting

## Windows

**Q: I need to inject a SYSTEM level process, how can I do that?**

Fermion needs to run as Administrator with `SeDebugPrivilege`. Launch PowerShell as Administrator and start Fermion from there. Running Fermion itself as SYSTEM (for example through psexec) has caused Electron to freeze since Electron 8.

## Linux

**Q: I can't attach to a running process?**

The kernel's ptrace restrictions usually block it; the error appears in Output. Run Fermion or the Frida server as `root`, or relax the restriction with `sudo sysctl kernel.yama.ptrace_scope=0`.

## General

**Q: My old script fails with `TypeError: not a function`.**

It most likely uses an API that Frida 17 removed. See [Writing Scripts for Frida 17](Writing-Scripts-for-Frida-17).

**Q: Why can't the REPL see the variables in my script?**

Every Frida script has its own JavaScript scope, and the REPL is a separate script from the one in the Editor. Define what you want to explore at the prompt, or have your script `send()` or `console.log` it.

**Q: I want to build Fermion against a newer Electron or Frida. Do I need to match a specific Electron prebuild?**

No. Frida 17's Node bindings ship runtime-agnostic N-API prebuilds, so bump the versions in `Fermion/package.json` and reinstall.

**Q: Where are my hooks and bookmarks kept?**

In `workspace.json` in Fermion's data folder (`%APPDATA%\fermion` on Windows, `~/.config/fermion` on Linux, `~/Library/Application Support/fermion` on macOS). It is written a moment after each change. Delete it to start clean.

**Q: Where do the editor's type definitions, the REPL's `help` text and the Docs window come from?**

All three come from `node_modules/@types/frida-gum/index.d.ts`, so they describe the Frida that is installed. The index behind `help` and the Docs window is generated from it during `npm run build`.

**Q: Tracing made the target slow or unstable.**

Call tracing is resource intensive. Fermion samples hot functions and caps the size of a graph, but tracing a function that does a great deal of work can still stall or crash a process. Prefer narrower functions.

---

Next: **[Contributing &amp; Development](Contributing-and-Development)**.
