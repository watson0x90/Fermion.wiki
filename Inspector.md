# Inspector

The [Session](#session) tab is where you pick a target and manage the live session; the [Inspector](#inspector-views) is a set of views of the process you are attached to — its modules, memory, disassembly, threads, and more.

## Session

The **Session** tab is where you choose what to instrument and manage the live session. From top to bottom it has the **Device** picker (`local`, or a USB device or remote `frida-server`; see [Remote &amp; USB Devices](Remote-and-USB-Devices)), **Spawn new** for starting a program under Frida, the live-session controls (caught children, a suspended process's **Resume**, and, when a session ends, why and how to start it again), and the process tree that is the primary way to pick a target.

![The Session tab: the device bar, Spawn new, and the process tree](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-session.png)

Reload and Detach, and a cue for any session state that needs you, live in the [status bar](The-Interface#the-window) rather than here, so they are reachable from every tab.

### The process tree

The processes on the selected device as a parent → child tree, so you can tell which `chrome.exe` is which.

- **Filter** by name or PID. Parents of a match stay visible for context.
- Click the arrow on a row to collapse or expand its children.
- **Attach** from a row with its button (shown on hover) or by double-clicking it.
- The attached process is highlighted. **Only ancestry** narrows the tree to that process, its parents and its children.
- **Refresh** re-reads the list. A device that does not report parent PIDs gets a flat list and a note saying so.

## Inspector views

Views of the attached process. They only observe it, with one exception you have to switch on: **Edit** in the Memory view, which writes bytes (see below). With Edit off, nothing in the Inspector writes to the target's memory. (A **Watch** sets hardware watchpoints or changes the protection of a page while it runs, and **Heap** hooks the allocator while it tracks; both put things back.) Each view loads when you open it and again when you press **Refresh** or come back to it. **Auto**, on the Threads list and the Memory hex view, re-reads every 2 seconds while the view is open, which is handy for watching a buffer change.

![Inspector: a thread's registers and backtrace](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-inspector.png)

### Modules

**Modules** lists every loaded module with its base address and size. Select one to list its **exports** or **imports**, with a filter. Click any address to open it in Memory.

### Memory

**Memory** has these parts:

- A **hex view** of 256 bytes. Type an address and press Go, or page with ◀ ▶.
- **Ranges**: the mapped memory ranges with at least the chosen protection (`r--`, `rw-`, `r-x`, `rwx`). Click one to view it.
- **Scan**: search those ranges for hex bytes (`4d 5a ?? 00`, where `??` matches any byte) or for text. Click a result to see it in the hex view with the match marked. A pattern needs at least two concrete bytes. A scan stops after 500 matches or 8 seconds and says so.
- **Edit** (off by default) lets you write bytes. Switch it on, click the byte where the write starts, and type the new bytes as hex (`90 90`, `0xc3`) or as text. The bytes that would be replaced are outlined in the view and shown beside the new ones; nothing is written until you press **Write**. Up to 4096 bytes go in one write, which must fit inside one mapped range.
- **Writes** lists what you wrote in this process, with the bytes each write replaced. **Revert** puts them back. When two writes cover the same bytes, revert the later one first; Fermion says so if you try the other order. Output records every write and revert with both sets of bytes.

Writing works on data and on code. Code is patched the way Frida patches it, so it works on pages that are not writable, and read-only data is made writable only for the moment of the write. Things to know:

- A write takes effect at once in a running process. Overwriting code a thread is executing, or a pointer something is about to follow, can crash the target.
- The list of writes is kept while Fermion is open and belongs to the process: it is not shown for another process and is not saved. The written bytes stay in the process after you detach.
- Memory that Frida itself allocated (with `Memory.alloc` in a script, for example) is hidden from the Inspector by Frida and can be neither read nor written here.

![Inspector: a text scan and its match in the hex view](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-memory.png)

### Disassembly

**Disassembly** shows the instructions at an address. Type an address and press Go, or send one here from the address menu (below). Calls are blue, jumps amber and returns red. A call or jump to a fixed address shows where it goes: click that to follow it, and **◀** to come back. **More** continues the listing; it ends at the end of the memory range, or where the bytes stop being instructions. The header names the function and the memory's protection, and memory that is not executable is flagged, since its bytes may not be code.

### Coverage

**Coverage** records which code runs while you use the program. Choose the threads (all of them, including threads that start while recording, or one) and what to record (everything except system libraries, one module, or everything), press **Record**, do the thing you are interested in in the target, and press **Stop**. The view then lists the modules that ran with how many basic blocks and how much code. A recording can be saved in two forms:

- **Save drcov…** writes the standard drcov file. Load it into Lighthouse (IDA Pro, Binary Ninja) or Dragondance (Ghidra) to see the code that ran painted onto the disassembly, or to compare two runs.
- **Save text report…** writes plain text made to be read by a person or handed to a language model: a header saying what was recorded and how to read it, a table of modules, and, for each module, the functions that ran with their offset, block count and bytes. Offsets are relative to the module base, so they can be looked up in any disassembler.

Things to know:

- The program runs slower while recording. Leaving system libraries out (the default) keeps it usable and the result readable. A recording stops by itself after 10 minutes or 2,000,000 blocks (these are the defaults; see [Limits](Settings-Themes-and-Shortcuts) in Settings).
- A block is recorded once, the first time it runs. How often it ran is not recorded; use **Follow** on the Threads view for call counts.
- Function names in the text report come from the symbols Frida can find. In a module without debug symbols a block is named after the nearest exported symbol before it, so trust the offsets over the names there. The report says this too.
- Code that is not in any module (code generated at run time by a JIT, for example) is counted but cannot be put in a drcov file, which describes code by module and offset.
- The saved file is written by Fermion's main process to the place you pick; the recording stays available to save until you record again, even after the session ends.

### Watch

**Watch** shows which code reads or writes some bytes of data. Enter an address and how many bytes (1 to 4,096), or right-click an address anywhere and choose **Watch reads and writes**; press **Watch**, use the program, and press **Stop**. Each place that touched the bytes is listed: whether it read or wrote, the function it is in, how many times it was seen, the last byte it touched and the threads it ran on. Select a place for the call stack of its first access. The list fills in while the watch runs.

A watch is kept in one of two ways, and the line under the toolbar says which:

- **Exact** (Windows, 64-bit and 32-bit programs): the processor's own hardware watchpoints. Every access is counted, nothing about the memory changes, and system calls on it work as usual. It covers a few bytes: two aligned pieces of 1, 2, 4 or 8 bytes (so 8 bytes at an address that is a multiple of 8, or 16 at one that is, but not 8 bytes at an odd address).
- **Sampled** (everything else, up to 4,096 bytes): the page the bytes are on is trapped, and the trap is used up by the first access to the page. Fermion puts it back a few milliseconds later, over and over, so the counts are a lower bound and something that touches the bytes once, right after another access, can be missed.

**Exact when possible** (the default) uses the first where it can and says why when it cannot. **Sampled (page trap)** asks for the second.

Things to know about an exact watch:

- Every thread is given the watchpoints, and a thread that starts later gets them as it starts. Starting a thread takes a little longer meanwhile.
- The address shown for a place is the instruction after the one that touched the bytes; the function name is right either way.
- A read or write made by the kernel on the program's behalf (a `ReadFile` into the bytes, say) is not seen: watchpoints fire for the program's own instructions.
- It uses the processor's four watchpoint slots. A debugger, or a script of yours, that sets hardware breakpoints on the same program will collide with it.
- It stops by itself after 10 minutes or 200,000 accesses (these are the defaults; see [Limits](Settings-Themes-and-Shortcuts) in Settings). Each access costs a trap, so bytes touched in a tight loop slow that loop down a lot.
- Handling a trap must not itself touch the watched bytes, or it traps again without end and the program dies. That is why stacks are refused; ordinary heap and global data are fine.

Things to know about a sampled watch:

- Accesses to other bytes on the same page are counted apart and hidden until you press **Show them**. A busy neighbour on the page takes samples away from the bytes you are watching.
- A system call that is handed the watched memory fails while the watch is on (the kernel will not go through the trap). Watch a buffer the program fills itself, not one it passes to `ReadFile` or `read`.
- While the watch runs the Memory view will not read or write that page.
- A Frida script of yours that reads the watched bytes (a hook handler, say) is not listed, and may get an access error instead of the bytes.
- It stops by itself after 10 minutes, and when the memory is freed.

Either way only data can be watched: code is refused (hook it instead), and so is a thread's stack, which the handling of a trap itself uses. There is one watch at a time, and it ends with the session, leaving the program as it was.

### Heap

**Heap** records the blocks the program allocates and frees, each with the call stack that did it, and tells you which block an address is in or was in. Press **Track**, use the program, then type an address and press **Find block** (or right-click an address anywhere and choose **Find heap block**). The answer is one of:

- **Inside a live block**: its size and start, where in it the address is, and the call stack that allocated it.
- **Inside a block that has been freed**: the same, plus the call stack that freed it. Using that address now is a use after free.
- **Inside a live block whose memory belonged to blocks freed earlier**: the allocator has handed the memory out again, so a pointer kept from before now reaches the new block. Both the new block and the freed ones are shown.
- **Not inside any recorded block**: it was allocated before tracking began, is outside the size range, or is not heap memory.

On Windows, an address nothing was recorded about is also put to Windows itself, which lists the blocks of its heaps. That works with no tracking at all, so **Find block** can be used straight after attaching:

- **Inside a live block that was not recorded**: its size and start, but no call stack, since nobody was watching when it was allocated.
- **In heap memory that is free right now**: a pointer to it is stale. If the block was freed while tracking ran, who freed it is shown as above.
- **Not inside any block in use**: not heap memory, or a small block that was freed (Windows does not always list those as free space).

While tracking runs the view also lists the places that hold the most live memory, each named by its nearest callers outside the allocator, which is a quick way to see what is growing.

Things to know:

- Who allocated and who freed a block is known only for blocks allocated while tracking runs. Start tracking before the step you are interested in.
- Asking Windows takes a few hundredths of a second and holds each heap's lock while it is read, so the program's own allocations wait that long. Elsewhere than Windows there is no such list, and only recorded blocks are known.
- Taking a full call stack for every block slows a program that allocates a lot (node ran three to five times slower here). There are two ways to keep it fast:
  - Give a size range (**Blocks from … to … bytes**; both the same for one exact size) and the other sizes cost almost nothing.
  - Change **Call stacks** from **Full** to **Fast**, which cost nothing that could be measured here. A fast stack is right about the first few frames (who called the allocator) and can have wrong frames mixed in further up, so a block found that way says so. This was measured on Windows only.

  **None** takes no call stacks at all: an address is still matched to its block, with its size and whether it was freed, but not who allocated or freed it. The choice is remembered.
- On Windows the hooks are on `RtlAllocateHeap`, `RtlReAllocateHeap` and `RtlFreeHeap` in `ntdll.dll`, which `HeapAlloc`, `malloc` and `operator new` all end up in. Elsewhere they are on `malloc`, `calloc`, `realloc` and `free`, and on `aligned_alloc`, `memalign` and `posix_memalign` where the C library has them. Memory from `VirtualAlloc` or `mmap` is not seen.
- **Own allocators.** A program that hands out memory from a pool or an arena of its own does not ask the system for each block, so those blocks are not seen unless you name its functions. Open **Own allocators**, add one, and give:
  - the function that allocates, as `module!function`, or `module+0xoffset` for one without a name, and which of its arguments is the size. Its result is taken as the block;
  - optionally the function that frees, and which of its arguments is the block. Without it, blocks are recorded but never seen freed.

  Up to 8 can be named, and they are remembered. What such an allocator takes from the system inside its own call is not counted a second time. A function that takes no size (a pool of equal objects) cannot be described yet.
- Tracking stops by itself after 10 minutes. Up to 200,000 live blocks are recorded and the newest 20,000 freed ones are kept (these are the defaults; see [Limits](Settings-Themes-and-Shortcuts) in Settings); the view says when a limit was reached. What was recorded can be looked up until tracking is started again or the session ends.
- A program built without frame pointers or unwind information gives short or wrong call stacks. Trust the first frames more than the last.

### Strings

Select a module in the Modules view and choose **Strings** (beside Exports and Imports) to list the text in it: ASCII strings and UTF-16 ones, each with its address. Type in the search box to keep the strings that contain what you typed; the search runs in the target once you pause typing. The list shows the first 2,000 and says how many there are in all, so search to narrow it. Code is not searched (its bytes spell things by accident), and a very large module is given 8 seconds: the view says when that cut the search short.

### References

**References** answers "what uses this?". Right-click an address anywhere (a string, a function, a global) and choose **Find references**, or enter one in the References view. It lists:

- the **instructions** that refer to it: calls and jumps to it, and code that takes its address, each shown as disassembled and opening in Disassembly;
- the **pointers** to it: entries of tables and vtables, saved callbacks, each opening in Memory.

Things to know:

- One module is searched: the one the address is in, or the one you name in the **in** field (to find what in `app.exe` calls a function of `kernel32.dll`, say).
- Instructions are found on x86 and x64. A candidate is listed only if it disassembles to an instruction that really reaches the address, so what is listed is right; a short jump inside a function, with a one-byte distance, is not looked for. On other processors only pointers are found.
- A call that goes through a pointer (an import, a virtual call) refers to the pointer, not to the function. Look for references to the pointer's address instead: for an imported function that is its address in the Imports list.
- Up to 200 of each kind are listed, and a large module is given 10 seconds.

### The address menu

Right-click an address anywhere in Fermion (a register, a backtrace frame, a symbol, a hex row, a scan result, an instruction, a function found in Hooks, a caller of a hooked call) for:

| Item | Does |
| --- | --- |
| **Copy address** | Puts it on the clipboard. |
| **Open in Memory** | Shows it in the hex view. |
| **Open in Disassembly** | Shows the instructions there. |
| **Hook this address** | Places a hook there and opens it in the [Hooks](Hooks) tab. |
| **Find references** | Lists the instructions and pointers in its module that refer to it. |
| **Watch reads and writes** | Hands it to the Watch view, to see which code touches the data there. |
| **Find heap block** | Looks it up in the Heap view: which block it is in, who allocated it, who freed it. |
| **Name this address…** | Gives it a name of your own, shown for that address in every view (see below). |
| **Bookmark** | Saves the place under Inspector → Bookmarks. |

The menu key on the keyboard opens it too, and the arrow keys move through it.

### Names for addresses

A bookmark's label is also a name for its address, and every view uses it. Choose **Name this address…** in the address menu, type a name, and from then on that address is shown by it: in backtraces, as a call target and as a label above the instruction in Disassembly, in the callers of a hooked call, and in the call stacks of a memory watch or a heap block. An address a little after a named one (within 4 KB, so most likely inside the same function) is shown as the name plus an offset, such as `parse_packet+0x40`.

- A name inside a module is kept as module and offset, so it still fits when the module loads at another address, in a later run or on another machine.
- Your name takes the place of what the target says about the address. In a program without symbols that is usually the nearest export, which can be far away and wrong; the tooltip still shows the address and where it is.
- Rename or remove a name under Inspector → Bookmarks. A label that only repeats the address or the place (the default for a plain bookmark of an address with no symbol) is not used as a name.
- Names belong to the set of hooks and bookmarks of the program you are attached to.

### Bookmarks

**Bookmarks** are places you saved with the address menu. Each has a name and a note you can edit in place, and opens in Memory or Disassembly. A bookmark inside a module is kept as module and offset, so it points at the same code or data when the module is loaded at another address, in a later run or another process; the row shows where that is now, or says the module is not loaded in this process. Bookmarks are saved automatically, in the set of the program they were made in (see **Set** under [Hooks](Hooks)), and are listed with or without a session.

### Threads

**Threads** lists each thread with its state and where it is. Select one for its register values and a backtrace with symbol names. Click a register value or a frame to open that address in Memory. Register values are a snapshot from the last refresh.

### Follow

**Follow** (on a selected thread) uses Frida's Stalker to count the calls that thread makes. Press it, let the thread run, then press **Stop**: the functions it called are listed, most-called first, and clicking one opens it in Memory. Only one thread can be followed at a time, and a follow ends by itself after 15 seconds. Following is much heavier than the other views: the thread runs through instrumented copies of its code, so it is slower while followed, and, as with tracing, a fragile target may not tolerate it.

The menu beside **Follow** sets what is followed:

| Choice | What Stalker follows |
| --- | --- |
| **Follow everything** | All the code the thread runs. |
| **Skip system libraries** | Everything except modules under the system directories (`C:\Windows`, `/usr/lib`, `/System`, …). |
| **Only one module** | The module you name (suggestions come from the loaded modules), plus code that belongs to no module, such as JIT-compiled code. |

A call *into* code that is left out is still counted; what that code does inside is not. Leaving code out makes the thread run faster while it is followed and keeps the result to the code you care about. Code that a skipped library calls back into (a callback, for instance) is not seen either.

Above the result, **Filter functions** narrows the list by name, module or address, **By module** groups the functions under their modules with each module's call and function totals (click a module to open it), and the disk button saves the functions shown as a CSV file. Module totals count every function the thread called, including those beyond the 300 most-called that are listed.

An address outside every readable range is refused rather than read. That includes stack guard pages, which must not be touched.

---

Next: **[The .NET Tab](The-.NET-Tab)** for inspecting managed programs.
