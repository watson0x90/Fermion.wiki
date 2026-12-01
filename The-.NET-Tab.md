# The .NET Tab

The **.NET** tab inspects a managed (.NET) program: it lists the types and methods a target holds, hooks a method to watch its calls with the arguments and return value decoded by type, and reads a class's static values. It works with both **.NET Framework** and modern **.NET** (Core / 5+), on **Windows, 64-bit targets**.

![The .NET tab: a cross-assembly name search, a type's methods with their badges and signatures, and a hooked method](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-dotnet.png)

- **Runtime.** On attach, the tab reports which .NET runtime the process is running (or that it is not a .NET program). This only looks at the loaded modules; nothing is loaded into the target.
- **Load .NET helper.** Browsing needs Fermion's small managed helper in the target. **Load .NET helper** asks the runtime already running there to load it (through `mscoree` on .NET Framework, `hostfxr` on modern .NET). This is the one action in the tab that changes the target, so it is deliberate — nothing is loaded until you press it. The helper stays until the program exits.
- **Browse.** After loading, drill **assemblies → types → methods**. Each level has a filter; a method shows a static/instance badge, modifier badges (virtual / abstract / generic / async) and its full signature, and **Hook** is disabled for a method that can't be hooked. A type row expands to show its kind, base class and interfaces. Nothing is compiled while you browse.
- **Search.** The search box finds types, methods, fields and properties by name across *every* loaded assembly, so you don't need to know where something lives. Toggle the **depth** (Types / Methods / Fields / Properties) to narrow what's searched; a result clicks through into the browser at its type. Search only reads metadata — nothing is loaded or run. Long result sets are capped, with a note when they are.
- **Hook.** **Hook** on a method places an interceptor on its native entry. Each call is listed with its arguments and return value shown by declared type — strings as text, `bool` as true/false, numbers and `char` as themselves, `this` for instance methods, and other objects as their type and address. The **Hooked** list shows each hook with a running call count and an × to remove it.
- **Static values.** The **Statics** toggle on a type reads its static fields and properties on demand, without a hook. A value that is a complex object can be expanded one level to its instance fields. Reading static values does not change the target's behaviour.
- **Export.** **Export** writes a JSON snapshot of the current view (the list on screen) and the hook call log to a file you choose. It writes to your disk only; the target is untouched.

## What it does not do, for now

- **Inlined or very small methods** can't be hooked — there is no separate entry to attach to. A method the runtime inlined into its caller never reaches a hook.
- **Floating-point** arguments and return values aren't shown (they travel in registers the hook doesn't read); they read as *(floating-point, not shown)*.
- **Object fields at a hook** aren't expanded. A managed object can move in memory during a call, so Fermion shows an object argument as its type and address rather than reading its fields from that pointer. Static object values are read safely by the helper and *can* be expanded.
- **Single-file** and **native-AOT** programs aren't supported (there is no separate runtime to load the helper through), nor are 32-bit targets or platforms other than Windows.

The helper is a small managed library built from `Fermion/dotnet/helper` by `npm run build:dotnet` and shipped beside the app; it is loaded only when you press **Load .NET helper**.

---

Next: **[Graph](Graph)** for tracing an exported function and drawing what it calls.
