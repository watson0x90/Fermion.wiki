# Fermion

Fermion is a desktop IDE for [Frida](https://frida.re). It wraps [frida-node](https://github.com/frida/frida-node) and the [Monaco editor](https://microsoft.github.io/monaco-editor/) in an Electron app, so you can write a Frida script, inject it into a process, and watch its output in one window. Around the editor it adds a live REPL, a process tree, an inspector for the target's modules, memory and threads, a call-graph tracer, and a tab for inspecting managed (.NET) programs.

![Fermion: a script hooking CreateFileW, with its output on the right](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-overview.png)

> **Maintained fork.** This is [@watson0x90](https://github.com/watson0x90)'s maintained continuation of the original [FuzzySecurity/Fermion](https://github.com/FuzzySecurity/Fermion) by [Ruben Boonen (@FuzzySec)](https://twitter.com/FuzzySec), with full credit to the original author. Version 2 rebuilds the app on a secured main/renderer split with a React interface (Electron 45, Frida 17, Monaco 0.57).

## Get started

```
npm install
npm start
```

Run that from the `Fermion` folder, or grab a pre-built package from the [releases](https://github.com/watson0x90/Fermion/releases) page. The full details are on **[Installation &amp; Running](Installation-and-Running)**, and **[Your First Session](Your-First-Session)** walks through attaching to a process and placing your first hook.

## Explore the wiki

| Page | What it covers |
|---|---|
| [Installation &amp; Running](Installation-and-Running) | Releases, running from source, building a standalone package, per-OS notes |
| [Your First Session](Your-First-Session) | Attaching or spawning, loading a script, catching child processes |
| [The Interface](The-Interface) | The window layout, the Editor (TypeScript, packages), Output, the REPL |
| [Hooks](Hooks) | Hooking functions without a script, Windows presets, how hooks behave |
| [Inspector](Inspector) | The Session tab (device, Spawn, process tree) and the Inspector views: modules, memory, disassembly, coverage, watch, heap, strings, references, threads, bookmarks |
| [The .NET Tab](The-.NET-Tab) | Inspecting managed programs: search, browse, hook, static values, export |
| [Graph](Graph) | Tracing an exported function and drawing what it calls |
| [Remote &amp; USB Devices](Remote-and-USB-Devices) | Reaching a `frida-server` over USB or the network |
| [Settings, Themes &amp; Shortcuts](Settings-Themes-and-Shortcuts) | Preferences, the 16 color themes, keyboard shortcuts |
| [Writing Scripts for Frida 17](Writing-Scripts-for-Frida-17) | The API changes Frida 17 brought, and how to adapt older scripts |
| [FAQ &amp; Troubleshooting](FAQ-and-Troubleshooting) | Common questions for Windows, Linux, and in general |
| [Contributing &amp; Development](Contributing-and-Development) | The architecture, build commands, tests, and how releases are cut |

## What's in a name

A fermion can be an elementary particle, such as the electron, or it can be a composite particle, such as the proton. Fermions include all quarks and leptons, as well as all composite particles made of an odd number of these, such as all baryons and many atoms and nuclei.
