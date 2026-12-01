# Writing Scripts for Frida 17

Fermion ships Frida 17, which removed some long-standing APIs. Scripts written for older versions need small changes:

| Older scripts | Frida 17 |
|---|---|
| `Module.findExportByName('kernel32.dll', 'CreateFileW')` | `Process.getModuleByName('kernel32.dll').findExportByName('CreateFileW')` |
| `Module.getExportByName(mod, sym)` | `Process.getModuleByName(mod).getExportByName(sym)` |
| `Module.findExportByName(null, 'malloc')` | `Module.findGlobalExportByName('malloc')` |
| `Module.findBaseAddress(mod)` / `Module.getBaseAddress(mod)` | `Process.findModuleByName(mod).base` / `Process.getModuleByName(mod).base` |
| `Memory.readUtf16String(p)`, `Memory.writeU32(p, v)`, … | `p.readUtf16String()`, `p.writeU32(v)`, … |

The `Java`, `ObjC` and `Swift` bridges are also no longer built into the Frida runtime, so `Java.perform(...)` is not available to a plain script loaded here. A script that needs one installs it under [Packages](The-Interface#packages) and imports it, for example `import ObjC from 'frida-objc-bridge';`. Fermion's own tabs do not use the bridges yet, so Android and iOS targets are not otherwise supported.

The scripts in [`Examples`](https://github.com/watson0x90/Fermion/tree/master/Examples) have been updated to the Frida 17 export-lookup API. Several of them depend on a specific Windows build or target program, as their headers say.

---

Next: **[FAQ &amp; Troubleshooting](FAQ-and-Troubleshooting)**.
